# Plan de Pruebas de Carga

Análisis de capacidad del sistema ANB Rising Stars Showcase para determinar la capacidad máxima que pueden soportar los componentes del sistema.

---

## Objetivo

Ejecutar escenarios de prueba que permitan medir la capacidad máxima que pueden soportar algunos componentes del sistema. El resultado se expresa en este documento de análisis de capacidad con el que se simula el acceso, la carga, el estrés y la utilización de la aplicación.

---

## Lugar y Formato de Entrega

**Documentación del Plan:**
- [`/capacity-planning/plan_de_pruebas.md`](https://github.com/danrulloa/misw4204-2025-15-desarrollo-de-sw-en-la-nube/blob/main/capacity-planning/plan_de_pruebas.md) - Plan general con overview

**Documentación Detallada (Wiki):**
- Esta página - Plan de pruebas detallado
- [Pruebas-Escenario-1](Pruebas-Escenario-1) - Resultados de Capa Web
- [Pruebas-Escenario-2](Pruebas-Escenario-2) - Resultados de Worker

**Scripts de Prueba:**
- Scripts k6 en directorio `/K6/`
- Toda la documentación entregada vía GitHub

---

## Infraestructura para Ejecución de Pruebas

### Ambiente de Pruebas

**Recomendación del curso:** Realizar las pruebas desde equipo local para evitar bloqueos de AWS Academy.

**Nuestra implementación:**
- **Sistema Operativo:** Windows 11
- **Docker Desktop:** 4.x
- **Recursos asignados:**
  - CPU: 8 cores
  - RAM: 8 GB
  - Disco: 50 GB

### Servicios Evaluados

**Componentes del sistema:**
- **anb_api** (FastAPI) - API Core que recibe uploads
- **worker** (Celery + FFmpeg) - Procesamiento asíncrono de videos
- **rabbitmq** (RabbitMQ 3.10) - Message broker para tareas
- **anb-core-db** (PostgreSQL 15) - Base de datos principal
- **nginx** (Nginx 1.25) - Reverse proxy

**Stack de Observabilidad:**
- Grafana (dashboards y visualización)
- Prometheus (métricas de todos los servicios)
- Loki (agregación de logs)
- Promtail (recolección de logs)
- Exportadores: nginx-exporter, pg-exporter, cAdvisor

---

## Escenarios de Prueba

El documento "Entrega 1 - Análisis de Capacidad" define dos escenarios principales:

### Escenario 1: Capacidad de la Capa Web (Usuarios Concurrentes)

**Objetivo:** Determinar el número de usuarios concurrentes (y RPS asociado) que la API de subida soporta cumpliendo SLOs, sin estar limitado por la capa asíncrona.

#### Estrategia de Implementación

**Según el PDF:**
- Desacoplar la capa worker: devolver 202 y redirigir a un mock de cola

**Nuestra implementación:**
- La API ya devuelve respuesta inmediata (201) después de encolar en RabbitMQ
- El worker procesa de forma asíncrona sin bloquear la API
- Esto simula el comportamiento del mock: la API no espera al procesamiento

**Simulación de carga real:**
- Uploads de archivos de video reales (testVideo.mp4)
- Tamaño de archivo: ~10 MB
- Content-Type: video/mp4

#### Escenarios de Prueba

**1. Sanidad (Smoke Test)**
- **Objetivo:** Validar que todo responde y la telemetría está activa
- **Configuración:** 5 usuarios durante 1 minuto
- **Script:** `K6/1sanidad.js`
- **Comando:**
  ```bash
  k6 run K6/1sanidad.js \
    -e BASE_URL=http://localhost:8080 \
    -e FILE_PATH=K6/testVideo.mp4 \
    -e ACCESS_TOKEN=<your-token>
  ```

**2. Escalamiento Rápido (Ramp)**
- **Objetivo:** Observar degradación al aumentar usuarios
- **Configuración:**
  - Iniciar en 0 y aumentar hasta X usuarios en 3 minutos
  - Mantener 5 minutos
  - Repetir con X creciente: 100 → 200 → 300
- **Script:** `K6/2escalamiento.js`
- **Comando:**
  ```bash
  # Con 100 VUs (editar target en el script para 200 o 300)
  k6 run K6/2escalamiento.js \
    -e BASE_URL=http://localhost:8080 \
    -e FILE_PATH=K6/testVideo.mp4 \
    -e ACCESS_TOKEN=<your-token>
  ```

**3. Sostenida Corta**
- **Objetivo:** Confirmar estabilidad bajo carga constante
- **Configuración:**
  - Ejecutar 5 minutos en el 80% de X (mejor nivel previo sin degradación)
  - Por ejemplo: 80 VUs si 100 fue el máximo sin degradación
- **Script:** `K6/3sostenidaCorta.js` (ajustar VUs según resultados previos)
- **Comando:**
  ```bash
  k6 run K6/3sostenidaCorta.js \
    -e BASE_URL=http://localhost:8080 \
    -e FILE_PATH=K6/testVideo.mp4 \
    -e ACCESS_TOKEN=<your-token>
  ```

#### Criterios de Éxito/Fallo

**Capacidad Máxima** - Mayor número de usuarios concurrentes que cumple:

- ✅ **p95 de endpoints ≤ 1s** (criterio ideal del PDF)
- ⚠️ **p95 de endpoints ≤ 5s** (criterio ajustado considerando procesamiento real)
- ✅ **Errores (4xx evitables/5xx) ≤ 5%**
- ✅ **Sin resets/timeouts anómalos ni throttling del almacenamiento**

**Si se supera capacidad máxima:**
- Registrar el primer KPI que se degrada (CPU del API, ancho de banda, etc.)
- Usarlo como guía de mejora

#### Herramientas

**Generador de carga:**
- **k6** (Grafana k6) - Seleccionado por experiencia previa del equipo
- Alternativa sugerida en PDF: Locust o JMeter

**Justificación de k6:**
- Experiencia previa del equipo con la herramienta
- Scripting sencillo en JavaScript ES6
- Métricas detalladas out-of-the-box (p50, p95, p99)
- Alto rendimiento (escrito en Go)
- Open source y bien documentado

**Observabilidad:**
- Prometheus/Grafana para métricas del sistema
- APM con métricas expuestas por FastAPI
- Loki para logs en tiempo real

#### Salidas Esperadas

1. **Curva usuarios → latencia/errores**
   - Gráfico mostrando cómo aumenta latencia al incrementar VUs
   - Identificación del punto de quiebre

2. **RPS sostenido a capacidad máxima**
   - Ejemplo: "Soporta 450 usuarios concurrentes con 320 RPS manteniendo p95 1.0s"
   - Throughput máximo antes de degradación

3. **Bottlenecks con evidencias**
   - CPU 90% en API
   - Saturación de ancho de banda de subida
   - Pool de conexiones de PostgreSQL agotado
   - Screenshots de Grafana mostrando recursos

---

### Escenario 2 (Plan B): Rendimiento de la Capa Worker (videos/min)

**Objetivo:** Medir cuántos videos por minuto procesa el/los worker(s) a distintos niveles de paralelismo y tamaños de archivo.

#### Estrategia de Implementación

**Bypass de la web:**
- Inyectar directamente mensajes en la cola de RabbitMQ
- Script productor que publica tareas con payloads realistas
- Rutas a archivos en storage de pruebas

**Ventajas:**
- Medir capacidad pura del worker
- Sin limitaciones de la capa web
- Control preciso sobre cantidad de tareas

#### Diseño Experimental

**Variables a evaluar:**

1. **Tamaño de video:**
   - 50 MB
   - 100 MB

2. **Concurrencia de worker:**
   - 1 proceso/hilo por nodo
   - 2 procesos/hilos por nodo
   - 4 procesos/hilos por nodo

**Para cada combinación:**

1. **Pruebas de saturación:**
   - Subir la cantidad de tareas progresivamente en la cola
   - Observar throughput y tiempo de procesamiento
   - Identificar punto de saturación

2. **Pruebas sostenidas:**
   - Mantener número fijo de archivos en la cola que no la sature
   - Verificar estabilidad durante tiempo prolongado
   - Confirmar que cola no crece sin control

#### Métricas y Cálculos

**Throughput observado:**
- X = videos procesados / minuto
- Calculado sobre ventana de tiempo estable

**Tiempo medio de servicio:**
- S = tiempo_proceso_promedio por video
- Incluye: lectura, decodificación, transformación, escritura

**Utilización de recursos:**
- CPU usage del worker
- Memory usage
- Disk I/O
- Network I/O (si aplica)

#### Criterios de Éxito/Fallo

**Capacidad nominal:**
- Throughput sostenido (videos/min) sin degradación
- Ejemplo: "18.5 videos/min a 200 MB con 1 nodo × 4 hilos"

**Estabilidad:**
- Cola no crece sin control (tendencia ~0) durante la prueba
- Memory usage estable (sin leaks)
- CPU usage predecible

#### Herramientas Sugeridas

**Productor de mensajes:**
- Scripts Python/Go que publican a RabbitMQ
- Payloads con rutas a videos de prueba
- Control de rate de publicación

**Trazabilidad de jobs:**
- IDs correlacionados (enqueue → start → end)
- Logs estructurados con timestamps
- Métricas de Celery (tasks started, succeeded, failed)

**Perfilado del worker:**
- Métricas de CPU, I/O, red
- cAdvisor para métricas de contenedor
- Prometheus para métricas de Celery

#### Salidas Esperadas

1. **Tabla de capacidad por tamaño y configuración**

| Configuración | 50 MB | 100 MB |
|---------------|-------|--------|
| 1 nodo × 1 hilo | X videos/min | Y videos/min |
| 1 nodo × 2 hilos | X videos/min | Y videos/min |
| 1 nodo × 4 hilos | X videos/min | Y videos/min |

2. **Puntos de saturación y cuellos de botella**
   - CPU al 100% sostenido
   - Decodificación/encoding (FFmpeg)
   - Ancho de banda de lectura/escritura
   - Temp disk space

---

## Procedimiento de Ejecución

### Preparación del Ambiente

#### 1. Levantar el Sistema

```bash
# Clonar repositorio si no lo tienes
git clone https://github.com/danrulloa/misw4204-2025-15-desarrollo-de-sw-en-la-nube.git
cd misw4204-2025-15-desarrollo-de-sw-en-la-nube

# Levantar todos los servicios
docker compose up -d

# Verificar que todos estén healthy
docker compose ps
```

#### 2. Obtener Token JWT

```bash
# Registrar usuario de prueba
curl -X POST http://localhost:8080/auth/api/v1/signup \
  -H "Content-Type: application/json" \
  -d '{
    "email": "loadtest@example.com",
    "password1": "TestPass123!",
    "password2": "TestPass123!",
    "first_name": "Load",
    "last_name": "Test",
    "city": "Bogotá",
    "country": "Colombia"
  }'

# Login para obtener token
curl -X POST http://localhost:8080/auth/api/v1/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "loadtest@example.com",
    "password": "TestPass123!"
  }'

# Copiar el access_token de la respuesta
```

#### 3. Preparar Video de Prueba

```bash
# Verificar que existe
ls K6/testVideo.mp4

# Si no existe, agregar cualquier video MP4
# Recomendado: 10-50 MB, duración 20-60 segundos
```

#### 4. Configurar Observabilidad

**Abrir Grafana:**
```
URL: http://localhost:8080/grafana/
Credenciales: admin / admin
```

**Crear dashboard con métricas:**
- CPU y memoria de `anb_api` (desde Prometheus)
- Latencia de Nginx (nginx_upstream_response_time)
- Conexiones activas en PostgreSQL
- Mensajes en colas de RabbitMQ
- CPU y memoria de `worker`

**Abrir RabbitMQ Management:**
```
URL: http://localhost:15672
Credenciales: rabbit / rabbitpass
```

**Abrir Loki para logs:**
- En Grafana, ir a Explore
- Seleccionar Loki como datasource
- Query: `{container_name="anb_api"}` o `{container_name="worker"}`

### Ejecución de Escenario 1: Capa Web

#### Paso 1: Smoke Test

```bash
k6 run K6/1sanidad.js \
  -e BASE_URL=http://localhost:8080 \
  -e FILE_PATH=K6/testVideo.mp4 \
  -e ACCESS_TOKEN=<your-token>
```

**Validar:**
- ✅ Tasa de éxito ~100%
- ✅ Sin errores de conexión
- ✅ Telemetría activa en Grafana

#### Paso 2: Escalamiento con 100 VUs

```bash
k6 run K6/2escalamiento.js \
  -e BASE_URL=http://localhost:8080 \
  -e FILE_PATH=K6/testVideo.mp4 \
  -e ACCESS_TOKEN=<your-token>
```

**Durante la prueba, monitorear:**
- CPU/Memory de API en Grafana
- Latencias (p50, p95, p99) en output de k6
- Cola de RabbitMQ (mensajes acumulados)
- Logs de errores en Loki

**Registrar:**
- p95 de latencia
- RPS sostenido
- Tasa de errores
- Primer recurso que se satura

#### Paso 3: Escalamiento con 200 VUs

Editar `K6/2escalamiento.js`:
```javascript
export const options = {
    stages: [
        { duration: '3m', target: 200 },
        { duration: '5m', target: 200 }
    ],
}
```

Ejecutar y registrar mismas métricas.

#### Paso 4: Escalamiento con 300 VUs

Editar `K6/2escalamiento.js`:
```javascript
export const options = {
    stages: [
        { duration: '3m', target: 300 },
        { duration: '5m', target: 300 }
    ],
}
```

Ejecutar y registrar mismas métricas.

#### Paso 5: Prueba Sostenida

Con base en resultados previos, identificar capacidad sin degradación (ej: 100 VUs).

Ejecutar prueba al 80% (80 VUs):
```bash
# Editar K6/3sostenidaCorta.js para ajustar target a 80
k6 run K6/3sostenidaCorta.js \
  -e BASE_URL=http://localhost:8080 \
  -e FILE_PATH=K6/testVideo.mp4 \
  -e ACCESS_TOKEN=<your-token>
```

**Validar:**
- ✅ Latencia p95 estable durante 5 minutos
- ✅ Sin aumento de memoria (no hay leaks)
- ✅ Tasa de errores < 5%

### Ejecución de Escenario 2: Worker

**Nota:** Este escenario requiere scripts adicionales para inyectar mensajes directamente a RabbitMQ. La implementación se documenta en [Pruebas-Escenario-2](Pruebas-Escenario-2).

**Pasos generales:**

1. **Preparar videos de prueba:**
   - Archivo de 50 MB
   - Archivo de 100 MB
   - Colocar en storage accesible por worker

2. **Script productor de mensajes:**
   - Python con pika (cliente RabbitMQ)
   - Publicar N mensajes a la cola `video_tasks`
   - Payloads con rutas a archivos de prueba

3. **Configurar concurrencia del worker:**
   ```bash
   # 1 worker
   docker compose up -d --scale worker=1

   # 2 workers
   docker compose up -d --scale worker=2

   # 4 workers
   docker compose up -d --scale worker=4
   ```

4. **Ejecutar y medir:**
   - Publicar batch de tareas
   - Medir tiempo de procesamiento
   - Calcular throughput (videos/min)

---

## Análisis de Resultados

### Métricas de k6

**Latencia:**
- `http_req_duration` con percentiles (p50, p95, p99, max)
- Desglose: `http_req_sending`, `http_req_waiting`, `http_req_receiving`

**Throughput:**
- `http_reqs` - Total de requests
- Calcular RPS: total_reqs / duración_prueba_segundos

**Errores:**
- `http_req_failed` - Porcentaje de requests fallidos
- `checks` - Porcentaje de validaciones exitosas

### Métricas del Sistema (Prometheus)

**Queries útiles:**

```promql
# CPU de API
rate(container_cpu_usage_seconds_total{name="anb_api"}[1m])

# Memoria de API
container_memory_usage_bytes{name="anb_api"}

# Latencia de Nginx
histogram_quantile(0.95, rate(nginx_http_request_duration_seconds_bucket[1m]))

# Conexiones activas de PostgreSQL
pg_stat_database_numbackends{datname="anb_core_db"}

# Mensajes en cola de RabbitMQ
rabbitmq_queue_messages{queue="video_tasks"}
```

### Criterios de Evaluación

#### Escenario 1: Capa Web

**Capacidad Máxima:**
- Mayor número de VUs donde **p95 ≤ 1s** (ideal) o **p95 ≤ 5s** (ajustado)
- Y **errores ≤ 5%**
- Y **sin timeouts anómalos**

**Ejemplo de resultado:**
```
Capacidad máxima: 150 usuarios concurrentes
RPS sostenido: 125 RPS
p50: 1.8s | p95: 3.2s | p99: 4.8s
Tasa de error: 2.1%
Criterio: ✅ CUMPLE (p95 < 5s, errores < 5%)

Cuello de botella identificado:
- CPU del API al 85%
- Conexiones de PostgreSQL en 40/50 (80% del pool)
```

#### Escenario 2: Worker

**Capacidad Nominal:**
- Videos/min sostenido sin degradación
- Cola estable (no crece sin control)

**Ejemplo de resultado:**
```
Configuración: 1 nodo × 4 workers
Video 50 MB: 22.5 videos/min
Video 100 MB: 12.8 videos/min
Tiempo medio: 2.7s (50 MB), 4.7s (100 MB)

Cuello de botella:
- CPU al 95% (FFmpeg)
- Disk I/O en picos de 80 MB/s
```

---

## Identificación de Cuellos de Botella

### Posibles Limitantes por Componente

#### 1. Nginx (Reverse Proxy)

**Síntomas:**
- Conexiones activas cerca del límite de `worker_connections`
- Latencia alta en proxy (upstream response time)
- Errores 502 Bad Gateway

**Verificación:**
```promql
nginx_http_connections_active
nginx_upstream_response_time
```

**Soluciones:**
- Aumentar `worker_connections` en nginx.conf
- Ajustar `client_max_body_size` para uploads grandes
- Habilitar HTTP/2

#### 2. API Core (anb_api)

**Síntomas:**
- CPU al 90-100% sostenido
- Latencia creciente en procesamiento de requests
- Errores 500 Internal Server Error

**Verificación:**
```bash
docker stats anb_api
```

```promql
rate(container_cpu_usage_seconds_total{name="anb_api"}[1m])
container_memory_usage_bytes{name="anb_api"}
```

**Soluciones:**
- Escalar horizontalmente: `docker compose up -d --scale anb_api=3`
- Aumentar pool de conexiones a BD
- Optimizar validación de requests (Pydantic)
- Implementar caching (Redis)

#### 3. RabbitMQ

**Síntomas:**
- Cola `video_tasks` creciendo sin control
- Memory warning en RabbitMQ Management
- Mensajes en `video_dlq` (dead letter queue)

**Verificación:**
```bash
docker compose exec rabbitmq rabbitmqctl list_queues name messages consumers
```

```promql
rabbitmq_queue_messages{queue="video_tasks"}
rabbitmq_queue_messages{queue="video_dlq"}
```

**Soluciones:**
- Escalar workers: `docker compose up -d --scale worker=4`
- Ajustar prefetch_multiplier de Celery
- Aumentar límites de memoria de RabbitMQ
- Configurar flow control

#### 4. Worker (Celery + FFmpeg)

**Síntomas:**
- CPU al 100% sostenido
- Throughput menor que rate de uploads
- Cola acumulando mensajes

**Verificación:**
```bash
docker stats worker
docker compose logs worker | grep "Task.*succeeded"
```

**Soluciones:**
- Escalar horizontalmente workers
- Optimizar configuración de FFmpeg (preset, threads)
- Ajustar concurrency de Celery
- Considerar workers dedicados por tipo de tarea

#### 5. PostgreSQL

**Síntomas:**
- Conexiones activas cerca de `max_connections`
- Queries lentos (> 1s)
- Locks y waits

**Verificación:**
```promql
pg_stat_database_numbackends{datname="anb_core_db"}
pg_stat_database_tup_fetched{datname="anb_core_db"}
```

```bash
docker compose exec anb-core-db psql -U anb_user -d anb_core_db -c "SELECT * FROM pg_stat_activity;"
```

**Soluciones:**
- Aumentar `max_connections` en postgresql.conf
- Crear índices en columnas frecuentes (status, user_id)
- Aumentar pool size de SQLAlchemy
- Ajustar `shared_buffers` y `work_mem`

---

## Estrategias de Optimización y Escalabilidad

### Corto Plazo (Quick Wins)

#### 1. Escalar Workers Horizontalmente
```bash
docker compose up -d --scale worker=5
```
**Impacto:** Aumenta throughput de procesamiento de videos

#### 2. Ajustar Pool de Conexiones
```python
# En core/app/config.py
SQLALCHEMY_POOL_SIZE = 20  # aumentar de 10
SQLALCHEMY_MAX_OVERFLOW = 40  # aumentar de 20
```
**Impacto:** Reduce bottleneck en conexiones a BD

#### 3. Optimizar Nginx
```nginx
# En nginx/nginx.conf
events {
    worker_connections 2048;  # aumentar de 1024
}

http {
    keepalive_timeout 65;
    keepalive_requests 100;

    upstream api_upstream {
        server anb_api:8000;
        keepalive 32;  # connection pooling
    }
}
```
**Impacto:** Reduce latencia de proxy, aumenta conexiones concurrentes

#### 4. Configurar Celery para Mejor Throughput
```python
# En worker/celery_config.py
worker_prefetch_multiplier = 1  # evita acaparar tareas
task_acks_late = True  # ack después de completar
worker_max_tasks_per_child = 100  # reciclar workers
```
**Impacto:** Mejor distribución de carga entre workers

### Mediano Plazo

#### 1. Implementar Caching con Redis
- Cache de tokens JWT decodificados
- Cache de queries frecuentes (rankings)
- Cache de respuestas de endpoints públicos

#### 2. Optimizar Procesamiento de Uploads
- Streaming de archivos en lugar de buffering completo
- Validación asíncrona de archivos
- Compresión de uploads (gzip)

#### 3. Índices en PostgreSQL
```sql
-- Índices para queries frecuentes
CREATE INDEX idx_videos_status ON videos(status);
CREATE INDEX idx_videos_user_id ON videos(user_id);
CREATE INDEX idx_votes_video_id ON votes(video_id);
CREATE INDEX idx_videos_city_status ON videos(player_city, status);
```

#### 4. Rate Limiting
- Implementar límite de uploads por usuario
- Backpressure cuando RabbitMQ está saturado
- Throttling en endpoints públicos

### Largo Plazo

#### 1. Migrar a Cloud Storage
- AWS S3 para videos (offload de I/O local)
- CloudFront CDN para distribución
- Presigned URLs para uploads directos

#### 2. Kubernetes y Auto-Scaling
- Migrar de Docker Compose a Kubernetes
- HPA (Horizontal Pod Autoscaler) basado en CPU/Memory
- Node autoscaling según demanda

#### 3. Sharding de PostgreSQL
- Particionar por region/city
- Read replicas para queries de consulta
- Write master para inserts/updates

#### 4. Separación de Workers por Tipo
- Workers para videos pequeños (< 50 MB)
- Workers para videos grandes (> 50 MB)
- Prioridad diferencial por tipo de tarea

---

## Documentación de Resultados

Los resultados detallados de la ejecución de pruebas se documentan en:

### Escenario 1: Capacidad de la Capa Web

**Página:** [Pruebas-Escenario-1](Pruebas-Escenario-1)

**Contenido:**
- Resultados de pruebas con 100, 200, 300 VUs
- Gráficos de latencia vs usuarios concurrentes
- Curva de throughput (RPS)
- Evidencias de cuellos de botella (screenshots de Grafana)
- Análisis de degradación
- Conclusiones y recomendaciones

### Escenario 2: Rendimiento de la Capa Worker

**Página:** [Pruebas-Escenario-2](Pruebas-Escenario-2)

**Contenido:**
- Tabla de capacidad por configuración (1/2/4 workers × 50/100 MB)
- Gráficos de throughput (videos/min)
- Tiempo medio de servicio
- Análisis de saturación
- Evidencias de cuellos de botella
- Conclusiones y recomendaciones

---

## Scripts y Herramientas

### Scripts de k6

**Ubicación:** [`/K6/`](https://github.com/danrulloa/misw4204-2025-15-desarrollo-de-sw-en-la-nube/tree/main/K6)

- [`1sanidad.js`](https://github.com/danrulloa/misw4204-2025-15-desarrollo-de-sw-en-la-nube/blob/main/K6/1sanidad.js) - Smoke test (5 VUs, 1 min)
- [`2escalamiento.js`](https://github.com/danrulloa/misw4204-2025-15-desarrollo-de-sw-en-la-nube/blob/main/K6/2escalamiento.js) - Ramp-up test (100/200/300 VUs)
- [`3sostenidaCorta.js`](https://github.com/danrulloa/misw4204-2025-15-desarrollo-de-sw-en-la-nube/blob/main/K6/3sostenidaCorta.js) - Sustained load (100 VUs, 5 min)

### Justificación de Herramientas

#### ¿Por qué k6 y no Locust/JMeter?

El documento PDF sugiere Locust o JMeter como generadores de carga. Seleccionamos **k6** por:

1. **Experiencia previa del equipo** - Principal razón
2. **Facilidad de uso** - Scripts en JavaScript ES6
3. **Performance superior** - Escrito en Go, consume menos recursos
4. **Métricas detalladas** - p50, p95, p99 out-of-the-box
5. **Integración con Grafana** - Del mismo ecosistema (Grafana Labs)
6. **Open source** - Comunidad activa, bien documentado

k6 cumple todos los requisitos del análisis de capacidad y proporciona métricas compatibles con los criterios del PDF.

---

## Referencias

**Documentación del Proyecto:**
- [Arquitectura del Sistema](Arquitectura-Descripción)
- [Observabilidad](Observabilidad)
- [Testing](Testing)

**Plan de Pruebas:**
- [Plan General en Repositorio](https://github.com/danrulloa/misw4204-2025-15-desarrollo-de-sw-en-la-nube/blob/main/capacity-planning/plan_de_pruebas.md)

**Resultados:**
- [Escenario 1: Capa Web](Pruebas-Escenario-1)
- [Escenario 2: Worker](Pruebas-Escenario-2)

**Herramientas:**
- [k6 Documentation](https://k6.io/docs/)
- [Prometheus Query Examples](https://prometheus.io/docs/prometheus/latest/querying/examples/)
- [Grafana Dashboards](http://localhost:8080/grafana/)

**Requisitos:**
- Documento: "Entrega 1 - Análisis de Capacidad.pdf"
- Documento: "Entrega 1 - Implementación de una API REST escalable.md"