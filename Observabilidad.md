## Stack de Observabilidad

El stack está compuesto por las siguientes herramientas integradas:

| Herramienta | Propósito | Acceso Externo | Credenciales |
|-------------|-----------|----------------|--------------|
| **Grafana** | Visualización y dashboards | http://localhost:8080/grafana/ | admin / admin |
| **Prometheus** | Recolección de métricas | Solo interno (vía Grafana) | - |
| **Loki** | Agregación de logs | Solo interno (vía Grafana) | - |
| **Promtail** | Recolección de logs | Solo interno | - |

### Exportadores de Métricas

Servicios que exponen métricas para Prometheus:

- **nginx-exporter** - Métricas de Nginx (requests, conexiones, upstreams)
- **pg-exporter-auth** - Métricas de PostgreSQL Auth DB
- **pg-exporter-core** - Métricas de PostgreSQL Core DB
- **cAdvisor** - Métricas de contenedores Docker (CPU, memoria, red, disco)
- **RabbitMQ** - Métricas integradas (mensajes, colas, conexiones)

---

## Acceso a las Herramientas

### Grafana (Principal punto de acceso)

**URL:** http://localhost:8080/grafana/

**Credenciales:**
- Usuario: `admin`
- Contraseña: `admin`

**Funcionalidades:**
- Dashboards para visualización de métricas
- Exploración de métricas desde Prometheus
- Consulta de logs desde Loki
- Alertas configurables
- Datasources pre-configurados (Prometheus y Loki)

**Nota:** Grafana es el ÚNICO servicio de observabilidad accesible directamente desde fuera del contenedor. Prometheus y Loki solo son accesibles internamente y se consultan a través de Grafana.

### Prometheus

**Acceso:** Solo interno. Se accede vía Grafana.

**Cómo usarlo:**
1. Abre Grafana: http://localhost:8080/grafana/
2. Ve a **Explore** (icono de brújula)
3. Selecciona **Prometheus** como datasource
4. Escribe consultas PromQL

**Targets configurados internamente:**
- Nginx Exporter (`nginx-exporter:9113/metrics`)
- PostgreSQL Auth (`pg-exporter-auth:9187/metrics`)
- PostgreSQL Core (`pg-exporter-core:9187/metrics`)
- RabbitMQ (`rabbitmq:15692/metrics`)
- cAdvisor (`cadvisor:8080/metrics`)

### Loki

**Acceso:** Solo interno. Se accede vía Grafana.

**Cómo usarlo:**
1. Abre Grafana: http://localhost:8080/grafana/
2. Ve a **Explore**
3. Selecciona **Loki** como datasource
4. Escribe consultas LogQL para buscar logs

**Configuración:**
- Retención de logs: 7 días
- Promtail recolecta logs automáticamente de todos los contenedores Docker
- Indexación por labels: `container_name`, `source`, `compose_service`

---

## Configuración

Las configuraciones de cada componente se encuentran en el directorio `observability/`:

### Prometheus

**Archivo:** `observability/prometheus/prometheus.yml`

```yaml
global:
  scrape_interval: 15s
  evaluation_interval: 15s

scrape_configs:
  - job_name: 'anb-api'
    static_configs:
      - targets: ['anb_api:8000']

  - job_name: 'nginx'
    static_configs:
      - targets: ['nginx-exporter:9113']

  - job_name: 'postgres-auth'
    static_configs:
      - targets: ['pg-exporter-auth:9187']

  - job_name: 'postgres-core'
    static_configs:
      - targets: ['pg-exporter-core:9187']

  - job_name: 'rabbitmq'
    static_configs:
      - targets: ['rabbitmq:15692']

  - job_name: 'cadvisor'
    static_configs:
      - targets: ['cadvisor:8080']
```

### Loki

**Archivo:** `observability/loki/config.yml`

Configuración para agregación de logs con retención de 7 días y compactación automática.

### Promtail

**Archivo:** `observability/promtail/config.yml`

Configuración para recolección de logs de contenedores Docker con labels automáticos.

---

## Métricas Disponibles

### Métricas de Nginx

- **Requests HTTP** totales y por código de estado
- **Conexiones activas**
- **Upstream health** (estado de backends)
- **Ancho de banda** (bytes enviados/recibidos)
- **Request rate** (req/s)

### Métricas de PostgreSQL

**Auth Database:**
- Conexiones activas
- Queries por segundo
- Locks
- Transacciones
- Cache hit ratio

**Core Database:**
- Conexiones activas
- Queries por segundo
- Tamaño de tablas
- Índices utilizados

### Métricas de RabbitMQ

- **Mensajes** en cola (ready, unacked, total)
- **Publish/Deliver rate**
- **Consumers** activos
- **Conexiones** activas
- **Memory usage**
- **Message throughput**

### Métricas de Contenedores (cAdvisor)

- **CPU usage** por contenedor
- **Memory usage** y límites
- **Network I/O** (bytes in/out)
- **Disk I/O** (read/write)
- **Uptime** de contenedores

---

## Logs

### Recolección de Logs

Promtail recolecta automáticamente logs de todos los contenedores Docker y los envía a Loki.

**Labels automáticos:**
- `container_name` - Nombre del contenedor
- `source` - Fuente del log (stdout/stderr)
- `compose_service` - Nombre del servicio en Docker Compose

### Consulta de Logs en Grafana

1. Abre Grafana: http://localhost:8080/grafana/
2. Ve a **Explore** (icono de brújula en el menú lateral)
3. Selecciona **Loki** como datasource
4. Usa LogQL para consultar logs

**Ejemplos de consultas LogQL:**

```logql
# Logs de la API Core
{container_name="anb_api"}

# Logs del Worker
{container_name="worker"}

# Logs con errores de cualquier servicio
{container_name=~".+"} |= "error"

# Logs de RabbitMQ con warnings
{container_name="rabbitmq"} |= "warning"

# Logs de Nginx con código 500
{container_name="nginx"} |= "500"
```

---

## Dashboards Recomendados

### Dashboard de Sistema General

Métricas clave a monitorear:

1. **Requests por segundo** (RPS) - API Core
2. **Latencia p95** - Tiempo de respuesta de endpoints
3. **Tasa de errores** - Porcentaje de requests con 4xx/5xx
4. **CPU y Memoria** - Uso de recursos por contenedor
5. **Mensajes en RabbitMQ** - Backlog de tareas
6. **Conexiones a BD** - PostgreSQL activas

### Dashboard de Worker

1. **Videos procesados** - Count de videos en estado "processed"
2. **Tasa de procesamiento** - Videos/minuto
3. **Mensajes en cola** - `video_tasks` queue depth
4. **Mensajes en DLQ** - `video_dlq` para detectar fallos
5. **CPU/Memoria del worker** - Uso de recursos

### Dashboard de Base de Datos

1. **Conexiones activas** - Por base de datos
2. **Queries por segundo** - Throughput
3. **Cache hit ratio** - Eficiencia de caché
4. **Locks** - Bloqueos activos
5. **Tamaño de tablas** - Crecimiento de datos

---

## Troubleshooting de Observabilidad

### Grafana no muestra datos

**Diagnóstico:**

1. Verificar que Grafana está corriendo:
   ```bash
   docker compose ps grafana
   ```

2. Verificar datasources configurados:
   - Ir a **Configuration > Data Sources** en Grafana
   - Verificar que Prometheus, Loki y Tempo estén conectados (check verde)

3. Verificar logs de Grafana:
   ```bash
   docker compose logs grafana
   ```

### Prometheus no recolecta métricas

**Diagnóstico:**

1. Verificar targets en Prometheus:
   - Ir a http://localhost:9090/targets
   - Verificar que todos los targets estén "UP"

2. Si un target está "DOWN":
   ```bash
   # Verificar que el servicio esté corriendo
   docker compose ps <servicio>

   # Verificar conectividad
   docker compose exec prometheus wget -O- http://<servicio>:<puerto>/metrics
   ```

### Loki no recibe logs

**Diagnóstico:**

1. Verificar que Promtail está corriendo:
   ```bash
   docker compose ps promtail
   ```

2. Ver logs de Promtail:
   ```bash
   docker compose logs promtail
   ```
---

## Mejores Prácticas

### Retención de Datos

- **Logs (Loki):** 7 días por defecto
- **Métricas (Prometheus):** 15 días por defecto (configurar en `prometheus.yml`)

Para producción, ajustar según necesidades de almacenamiento.

### Correlación de Eventos

Usar **correlation IDs** para rastrear requests a través de:
1. API Core (recibe request)
2. RabbitMQ (encola tarea)
3. Worker (procesa tarea)
4. Base de Datos (actualiza estado)

