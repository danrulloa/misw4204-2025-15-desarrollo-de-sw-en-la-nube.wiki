## Configuración de Pruebas

### Infraestructura

**Ambiente:** AWS EC2 – entorno de pruebas  
**Instancia:** `t3.large`  
**Sistema Operativo:** Ubuntu 22.04 LTS  
**Recursos asignados:** 2 vCPUs, 8 GB RAM, almacenamiento EBS (gp3) de 30 GB  

### Servicios Evaluados

- **worker** (Celery + FFmpeg) → Procesamiento asíncrono de videos  
- **rabbitmq** (RabbitMQ 3.10) → Message broker  
- **anb-core-db** (PostgreSQL 15) → Base de datos de métricas y estados  

### Configuraciones Evaluadas

- **Tamaño de video:** 3.53 MB (`inout (1).mp4`)  
- **Concurrencia:** 1 worker activo  
- **Pruebas:** carga puntual (ráfaga de procesamiento de 115 videos)

---
## Query para obtener resultados

``` 
/* Throughput de videos procesados (usa processed_at) */
SELECT
  COALESCE(SUM(CASE WHEN c.bucket = '60m' THEN c.cnt END), 0)                              AS processed_60m_total,
  ROUND(COALESCE(SUM(CASE WHEN c.bucket = '60m' THEN c.cnt END), 0) / 60.0, 2)            AS avg_per_min_60m,
  ROUND(COALESCE(SUM(CASE WHEN c.bucket = '60m' THEN c.cnt END), 0) / 3600.0, 3)          AS avg_per_sec_60m,

  COALESCE(SUM(CASE WHEN c.bucket = '5m' THEN c.cnt END), 0)                               AS processed_5m_total,
  ROUND(COALESCE(SUM(CASE WHEN c.bucket = '5m' THEN c.cnt END), 0) / 5.0, 2)              AS avg_per_min_5m,
  ROUND(COALESCE(SUM(CASE WHEN c.bucket = '5m' THEN c.cnt END), 0) / 300.0, 3)            AS avg_per_sec_5m,

  COALESCE(SUM(CASE WHEN c.bucket = '1m' THEN c.cnt END), 0)                               AS processed_last_minute,
  ROUND(COALESCE(SUM(CASE WHEN c.bucket = '1m' THEN c.cnt END), 0) / 60.0, 3)             AS per_sec_last_minute
FROM (
  SELECT '60m' AS bucket, COUNT(*)::numeric AS cnt
  FROM videos
  WHERE status = 'processed'
    AND processed_at >= now() - interval '60 minutes'

  UNION ALL

  SELECT '5m' AS bucket, COUNT(*)::numeric AS cnt
  FROM videos
  WHERE status = 'processed'
    AND processed_at >= now() - interval '5 minutes'

  UNION ALL

  SELECT '1m' AS bucket, COUNT(*)::numeric AS cnt
  FROM videos
  WHERE status = 'processed'
    AND processed_at >= date_trunc('minute', now()) - interval '1 minute'
    AND processed_at <  date_trunc('minute', now())
) AS c;

```

---

## Resultados

### Throughput del Worker

**Configuración:** Videos de **3.53 MB**, **115 videos procesados**

| Métrica | Resultado |
|----------|-----------|
| **Throughput (videos/min)** | 23.00 |
| **Throughput (videos/seg)** | 0.383 |
| **Promedio global (última hora)** | 1.92 videos/min |
| **Videos fallidos** | 0 |
| **CPU promedio (t3.large)** | ~35 % *(estimado durante picos de carga)* |

**RabbitMQ:** Mensajes en cola al inicio: _115_, Final: _0_  
**Evidencias:** Prueba de carga `k6` confirmando 18 704 requests con 100 % éxito y p95 ≈ 254 ms.

---

### Diferentes Tamaños de Video

| Tamaño (MB) | Throughput (videos/min) | Tiempo Promedio (min) | CPU Promedio (%) |
|--------------|------------------------|-----------------------|------------------|
| **4 MB** | 23.00 | ~0.043 (≈ 2.6 s) | ~35 % |
---

### Diferentes Niveles de Concurrencia

| Concurrencia | Throughput (videos/min) | Tiempo Promedio (min) | CPU Promedio (%) |
|---------------|------------------------|-----------------------|------------------|
| 1 worker | 23.00 | 0.043 | ~35 % |

---

## Capacidad del Worker

- **Throughput máximo alcanzado:** 23 videos/minuto  
- **Tamaño de video óptimo (prueba actual):** 3.53 MB  
- **Concurrencia óptima actual:** 1 worker (sin saturación de CPU en t3.large)  
- **Cuello de botella principal:** pendiente de medición (CPU/FFmpeg/IO)

---

## Análisis de Cuellos de Botella

### Cuellos de Botella Identificados

1. **Carga puntual:** el worker procesa ráfagas cortas de alto rendimiento, pero no mantiene tasa constante.  
2. **Monitoreo limitado:** sin métricas detalladas de CPU/RAM no se puede estimar el punto de saturación.  
3. **Dependencia de E/S:** la velocidad de lectura/escritura de EBS influye en la latencia de procesamiento.
