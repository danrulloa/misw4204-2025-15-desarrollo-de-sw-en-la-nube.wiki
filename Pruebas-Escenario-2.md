# Escenario 2: Rendimiento del Worker (Entrega 1)

Esta página documenta los resultados de las pruebas de carga del Escenario 2: Rendimiento de la Capa Worker, ejecutadas en la Entrega 1 del proyecto ANB Rising Stars Showcase.

---

## Objetivo

Medir cuántos videos por minuto procesa el/los worker(s) a distintos niveles de paralelismo y tamaños de archivo.

---

## Configuración de Pruebas

### Infraestructura

**Ambiente:** Docker Compose Local  
**Sistema Operativo:** Windows 11  
**Recursos:** 8 cores CPU, 8 GB RAM, 50 GB disco

### Servicios Evaluados

- **worker** (Celery + FFmpeg) - Procesamiento asíncrono
- **rabbitmq** (RabbitMQ 3.10) - Message broker
- **anb-core-db** (PostgreSQL 15) - Base de datos

### Configuraciones Evaluadas

- **Tamaños de video:** 50 MB, 100 MB
- **Concurrencia:** 1, 2, 4 workers
- **Pruebas:** Saturación y sostenidas

---

## Resultados

### Throughput del Worker

**Configuración:** Videos de _[COMPLETAR]_ MB, _[COMPLETAR]_ videos procesados

| Métrica | Resultado |
|---------|-----------|
| Throughput (videos/min) | _[COMPLETAR]_ |
| Tiempo promedio por video | _[COMPLETAR]_ minutos |
| Videos fallidos | _[COMPLETAR]_ |
| CPU promedio | _[COMPLETAR]_ % |

**RabbitMQ:** Mensajes en cola al inicio: _[COMPLETAR]_, Final: _[COMPLETAR]_

**Evidencias:** _[URL dashboards Grafana, RabbitMQ]_

---

### Diferentes Tamaños de Video

| Tamaño | Throughput (videos/min) | Tiempo Promedio (min) | CPU Promedio (%) |
|--------|------------------------|----------------------|------------------|
| _[PEQUEÑO]_ MB | _[COMPLETAR]_ | _[COMPLETAR]_ | _[COMPLETAR]_ |
| _[MEDIANO]_ MB | _[COMPLETAR]_ | _[COMPLETAR]_ | _[COMPLETAR]_ |
| _[GRANDE]_ MB | _[COMPLETAR]_ | _[COMPLETAR]_ | _[COMPLETAR]_ |

---

### Diferentes Niveles de Concurrencia

| Concurrencia | Throughput (videos/min) | Tiempo Promedio (min) | CPU Promedio (%) |
|--------------|------------------------|----------------------|------------------|
| 1 worker | _[COMPLETAR]_ | _[COMPLETAR]_ | _[COMPLETAR]_ |
| 2 workers | _[COMPLETAR]_ | _[COMPLETAR]_ | _[COMPLETAR]_ |
| 4 workers | _[COMPLETAR]_ | _[COMPLETAR]_ | _[COMPLETAR]_ |

---

## Capacidad del Worker

- Throughput máximo: _[COMPLETAR]_ videos/minuto
- Tamaño de video óptimo: _[COMPLETAR]_ MB
- Concurrencia óptima: _[COMPLETAR]_ workers
- Cuello de botella principal: _[CPU/FFmpeg/Red]_

---

## Análisis de Cuellos de Botella

### Cuellos de Botella Identificados

1. **_[COMPLETAR]_:** _[Descripción]_
2. **_[COMPLETAR]_:** _[Descripción]_
3. **_[COMPLETAR]_:** _[Descripción]_

### Evidencias

- _[URL capturas de métricas]_
- _[URL gráficos de Grafana]_
- _[URL logs relevantes]_

---

## Recomendaciones

### Corto Plazo

1. _[COMPLETAR]_
2. _[COMPLETAR]_

### Mediano/Largo Plazo

1. _[COMPLETAR]_
2. _[COMPLETAR]_

---

## Enlaces Relacionados

* [Plan de Pruebas](Pruebas-Plan) - Objetivos y escenarios
* [Escenario 1: Capa Web](Pruebas-Escenario-1) - Resultados de la capa web
* [Entrega 1](Entrega-1) - Detalles de la implementación
* [Observabilidad](Observabilidad) - Stack de monitoreo

---

**Nota:** Esta página documenta los resultados de las pruebas de carga de la Entrega 1. Los resultados están marcados como _[COMPLETAR]_ y deben completarse cuando se ejecuten las pruebas.

**Última actualización:** Noviembre 2025

