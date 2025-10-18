# Observabilidad

El proyecto incluye un stack de observabilidad que proporciona visibilidad sobre el comportamiento del sistema a través de métricas y logs.

---

## Stack de Observabilidad

El stack está compuesto por las siguientes herramientas integradas:

| Herramienta | Propósito | Acceso |
|-------------|-----------|---------|
| **Grafana** | Visualización y dashboards | http://localhost:8080/grafana/ (admin / admin) |
| **Prometheus** | Recolección de métricas | Solo interno (accesible vía Grafana) |
| **Loki** | Agregación de logs | Solo interno (accesible vía Grafana) |
| **Promtail** | Recolección de logs | Solo interno |

**IMPORTANTE:** Grafana es el ÚNICO servicio de observabilidad accesible externamente. Prometheus y Loki solo son accesibles internamente y se consultan a través de Grafana.

### Exportadores de Métricas

| Exportador | Target en Prometheus |
|------------|---------------------|
| nginx-exporter | `nginx-exporter:9113` |
| pg-exporter-auth | `pg-exporter-auth:9187` |
| pg-exporter-core | `pg-exporter-core:9187` |
| RabbitMQ | `rabbitmq:15692` |
| cAdvisor | `cadvisor:8080` |
| API Core | `anb_api:8000` (endpoint `/metrics`) |

---

## Acceso a Grafana

**URL:** http://localhost:8080/grafana/

**Credenciales:**
- Usuario: `admin`
- Contraseña: `admin`

### Funcionalidades de Grafana

**Exploración de Métricas:**
1. Ir a **Explore** (icono de brújula)
2. Seleccionar **Prometheus** como datasource
3. Escribir consultas PromQL

**Consulta de Logs:**
1. Ir a **Explore**
2. Seleccionar **Loki** como datasource
3. Escribir consultas LogQL

**Dashboards:**
- Crear dashboards personalizados para visualizar métricas y logs
- Los datasources de Prometheus y Loki están pre-configurados

---

## Configuración de Prometheus

**Archivo:** `observability/prometheus/prometheus.yml`

### Targets Configurados

Prometheus está configurado para recolectar métricas de los siguientes servicios:

```yaml
global:
  scrape_interval: 15s
  evaluation_interval: 30s

scrape_configs:
  - job_name: prometheus
    static_configs:
      - targets: ['prometheus:9090']

  - job_name: nginx
    static_configs:
      - targets: ['nginx-exporter:9113']

  - job_name: rabbitmq
    static_configs:
      - targets: ['rabbitmq:15692']

  - job_name: postgres_auth
    static_configs:
      - targets: ['pg-exporter-auth:9187']

  - job_name: postgres_core
    static_configs:
      - targets: ['pg-exporter-core:9187']

  - job_name: api
    metrics_path: /metrics
    static_configs:
      - targets: ['anb_api:8000']
```

**Verificar targets:**
Desde dentro del contenedor de Prometheus:
```bash
docker compose exec prometheus wget -O- http://localhost:9090/targets
```

---

## Configuración de Loki y Promtail

**Loki:** `observability/loki/config.yml`
- Agregación de logs
- Configuración de retención y compactación

**Promtail:** `observability/promtail/config.yml`
- Recolección de logs de contenedores Docker
- Envío automático a Loki
- Labels: `container_name`, `source`, `compose_service`

### Consulta de Logs en Grafana

Ejemplos de consultas LogQL:

```logql
# Logs de la API Core
{container_name="anb_api"}

# Logs del Worker
{container_name="worker"}

# Logs con errores de cualquier servicio
{container_name=~".+"} |= "error"

# Logs de RabbitMQ
{container_name="rabbitmq"}

# Logs de Nginx con código 500
{container_name="nginx"} |= "500"
```

---

## Servicios Monitoreados

### API Core (anb_api)
- Endpoint de métricas: `/metrics` en puerto 8000
- Logs recolectados automáticamente por Promtail

### Nginx
- Métricas exportadas por nginx-exporter
- Stub status disponible en `/nginx_status`

### PostgreSQL
- **Auth DB:** Métricas exportadas por pg-exporter-auth
- **Core DB:** Métricas exportadas por pg-exporter-core

### RabbitMQ
- Métricas nativas expuestas en puerto 15692
- Management UI disponible en http://localhost:15672 (rabbit / rabbitpass)

### Contenedores Docker
- Métricas de todos los contenedores recolectadas por cAdvisor

---

## Comandos Útiles

### Verificar servicios de observabilidad

```bash
# Ver estado de los servicios
docker compose ps grafana prometheus loki promtail

# Ver logs de Grafana
docker compose logs -f grafana

# Ver logs de Prometheus
docker compose logs -f prometheus

# Ver logs de Promtail
docker compose logs -f promtail
```

### Acceder a Prometheus internamente

```bash
# Verificar targets configurados
docker compose exec prometheus wget -O- http://localhost:9090/targets

# Consultar una métrica específica
docker compose exec prometheus wget -O- 'http://localhost:9090/api/v1/query?query=up'
```

### Verificar Loki

```bash
# Verificar que Loki está listo
docker compose exec promtail wget -O- http://loki:3100/ready

# Ver métricas de Loki
docker compose exec prometheus wget -O- http://loki:3100/metrics
```

---

## Troubleshooting

### Grafana no carga

**Solución:**
```bash
# Verificar estado
docker compose ps grafana

# Ver logs
docker compose logs grafana

# Reiniciar
docker compose restart grafana
```

### Prometheus no muestra datos

**Verificar targets:**
1. Acceder a Grafana: http://localhost:8080/grafana/
2. Ir a **Explore** > **Prometheus**
3. Ejecutar consulta: `up` (debe mostrar todos los servicios)

**Verificar desde línea de comandos:**
```bash
docker compose exec prometheus wget -O- http://localhost:9090/targets
```

### Loki no muestra logs

**Verificar Promtail:**
```bash
# Ver estado
docker compose ps promtail

# Ver logs de Promtail
docker compose logs promtail

# Verificar conectividad con Loki
docker compose exec promtail wget -O- http://loki:3100/ready
```

### Detener servicios de observabilidad

Si necesitas liberar recursos:
```bash
docker compose stop grafana prometheus loki promtail
```

---

## Archivos de Configuración

Todas las configuraciones se encuentran en el directorio `observability/`:

```
observability/
├── grafana/
│   └── provisioning/       # Datasources y dashboards
├── prometheus/
│   └── prometheus.yml      # Configuración de Prometheus
├── loki/
│   └── config.yml          # Configuración de Loki
└── promtail/
    └── config.yml          # Configuración de Promtail
```