Descripción del modelo de despliegue del sistema ANB Rising Stars Showcase, mostrando la distribución de componentes en contenedores Docker y sus interacciones.

---

## Diagrama de Despliegue
###  [¡¡OJO: PARA VER MEJOR EL DIAGRAMA ABRIR EN NUEVA PESTAÑA!!](https://private-user-images.githubusercontent.com/133672317/503005416-551f29f9-20ce-46bc-ba57-b8edfef6c553.png?jwt=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NjA5MDI4MjEsIm5iZiI6MTc2MDkwMjUyMSwicGF0aCI6Ii8xMzM2NzIzMTcvNTAzMDA1NDE2LTU1MWYyOWY5LTIwY2UtNDZiYy1iYTU3LWI4ZWRmZWY2YzU1My5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjUxMDE5JTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI1MTAxOVQxOTM1MjFaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT1jYTFhNWYwYjMzNGU5YjNmZDA1YmE5MzI3ZGRhMDYwZTE1YzRkZjBiZmFkNDdlMDdiOGRlOTc2OGNiZTk0ZDc4JlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCJ9.-zdhJEFnyzmHpG4ZfyaQL4sYXysRvdSdx2Qk1D1mE0g)
<img width="3600" height="300" alt="despliege" src="https://github.com/user-attachments/assets/551f29f9-20ce-46bc-ba57-b8edfef6c553" />
---

El diagrama muestra:
- **Host:** Docker Engine ejecutando 15 contenedores
- **Redes:** anb-public (externa) y anb-internal (interna aislada)
- **Cliente Externo:** Acceso HTTP/HTTPS al puerto 8080
- **Contenedores de aplicación:** anb_api, auth-service, worker, nginx
- **Contenedores de infraestructura:** PostgreSQL (auth y core), RabbitMQ
- **Stack de observabilidad:** Grafana, Prometheus, Loki, Promtail, cAdvisor, exporters
- **Volúmenes persistentes:** Datos de bases de datos, colas, logs y storage
- **Bindings de puertos:** Exposición controlada de servicios

---

## Vista General

- **Total de servicios:** 15 contenedores
- **Redes Docker:** 2 (anb-public, anb-internal)
- **Volúmenes persistentes:** 5 named volumes
- **Puerto expuesto:** 8080 (Nginx)
- **Archivo de orquestación:** [compose.yaml](https://github.com/danrulloa/misw4204-2025-15-desarrollo-de-sw-en-la-nube/blob/main/compose.yaml)

---

## Capas de la Arquitectura

El sistema está organizado en 6 capas principales:

1. **CI/CD & Calidad** - Herramientas de integración continua y análisis de código
2. **Capa de Borde** - API Gateway y punto de entrada externo
3. **Backend** - Servicios de aplicación y lógica de negocio
4. **Mensajería / Orquestación** - Message broker y procesamiento asíncrono
5. **Almacenamiento** - Bases de datos y persistencia
6. **Observabilidad** - Monitoreo, métricas y logs

---

## Capa 1: CI/CD & Calidad

### Componentes

#### Repositorio de código
- **Herramienta:** GitHub
- **Propósito:** Control de versiones y colaboración

**Funcionalidades:**
- Almacenamiento de código fuente
- Control de versiones con Git Flow
- Pull requests y code review
- GitHub Actions (CI/CD)

#### Runners
**Herramienta:** GitHub Actions Runners
**Propósito:** Ejecución de pipelines CI/CD

**Tareas:**
- Ejecución de tests unitarios
- Análisis de código estático
- Construcción de imágenes Docker
- Despliegue automatizado

#### Revisor de código estático
**Herramienta:** SonarQube (mencionado en documentación)
**Propósito:** Análisis de calidad de código

**Métricas:**
- Code coverage
- Code smells
- Bugs y vulnerabilidades
- Duplicación de código

#### Generación de carga
**Herramienta:** k6 (en desarrollo)
**Propósito:** Pruebas de carga y performance

**Estado:** En desarrollo para Entrega 1

#### Repositorio de imágenes
**Herramienta:** Docker Hub / GitHub Container Registry
**Propósito:** Almacenamiento de imágenes Docker

**Imágenes almacenadas:**
- anb_api
- anb-auth-service
- worker

---

## Capa 2: Capa de Borde (API Gateway)

### Nginx (nginx-proxy)

**Imagen:** nginx:1.25-alpine
**Puerto Expuesto:** 8080:80
**Propósito:** Reverse proxy y punto de entrada único

**Configuración:**
- **Contenedor:** nginx-proxy
- **Redes:** public, internal
- **Volúmenes:**
  - `./nginx/nginx.conf:/etc/nginx/nginx.conf:ro`
  - tmpfs en `/var/cache/nginx`, `/var/run`, `/var/tmp/nginx`
- **Seguridad:**
  - Filesystem read-only
  - `no-new-privileges:true`

**Rutas configuradas:**

| Ruta | Destino | Puerto | Propósito |
|------|---------|--------|-----------|
| `/api/*` | anb_api | 8000 | API Core |
| `/auth/*` | anb-auth-service | 8000 | Servicio de autenticación |
| `/rabbitmq/*` | rabbitmq | 15672 | RabbitMQ Management |
| `/grafana/*` | grafana | 3000 | Dashboards de observabilidad |
| `/nginx-health` | - | - | Health check |
| `/nginx_status` | - | - | Métricas para Prometheus |

**Características:**
- Client max body size: 100MB (para videos)
- Timeouts: 600s (procesamiento largo)
- Keepalive connections a upstreams
- DNS resolver interno de Docker

**Dependencias:**
- anb_api (health check)
- anb-auth-service (health check)
- rabbitmq (health check)
- grafana (started)

---

## Capa 3: Backend

### Servicio de Autenticación / Autorización

**Contenedor:** anb-auth-service
**Imagen:** Build desde `./auth_service/Dockerfile`
**Puerto Interno:** 8000
**Tecnología:** FastAPI + Python 3.12

**Responsabilidades:**
- Registro de usuarios
- Login con JWT
- Refresh tokens
- Validación de sesiones

**Configuración:**
- **Red:** internal
- **Volumen:** `./auth_service:/app` (development)
- **Comando:** `uvicorn app.main:app --host 0.0.0.0 --port 8000 --reload`
- **Health Check:** `GET /auth/api/v1/status` cada 15s
- **Restart Policy:** unless-stopped

**Dependencias:**
- anb-auth-db (PostgreSQL)

**Variables de Entorno:**
- `ENV` - Entorno (development/production)
- `PORT` - Puerto del servicio
- Credenciales de base de datos (desde .env)

---

### Core REST API

**Contenedor:** anb_api
**Imagen:** Build desde `./core/Dockerfile`
**Puerto Interno:** 8000
**Tecnología:** FastAPI + Python 3.12

**Responsabilidades:**
- Gestión de videos (CRUD)
- Sistema de votación
- Rankings dinámicos
- Publicación de tareas en RabbitMQ
- Exposición de métricas

**Configuración:**
- **Red:** internal
- **Volumen:** `./core/storage:/app/storage`
- **Health Check:** `GET /health` cada 15s
- **Restart Policy:** unless-stopped

**Dependencias:**
- anb-core-db (PostgreSQL)
- anb-auth-db (PostgreSQL - para validación de tokens)
- rabbitmq (para publicar tareas)

**Variables de Entorno:**
- `APP_ENV` - Entorno
- `CELERY_BROKER_URL` - URL de RabbitMQ
- `CELERY_RESULT_BACKEND` - Backend de resultados (rpc://)

**Endpoints expuestos:**
- `/health` - Health check
- `/metrics` - Métricas de Prometheus
- `/docs` - Swagger UI
- `/redoc` - ReDoc
- `/api/videos/*` - Gestión de videos
- `/api/public/*` - Endpoints públicos

---

## Capa 4: Mensajería / Orquestación

### Cola de mensajería

**Contenedor:** rabbitmq
**Imagen:** rabbitmq:3.10-management
**Puertos Internos:** 5672 (AMQP), 15672 (Management)
**Propósito:** Message broker para tareas asíncronas

**Configuración:**
- **Red:** internal
- **Volúmenes:**
  - `rabbitmq_data:/var/lib/rabbitmq`
  - `./rabbitmq/definitions.json:/etc/rabbitmq/definitions.json:ro`
  - `./rabbitmq/enabled_plugins:/etc/rabbitmq/enabled_plugins:ro`
- **Health Check:** `rabbitmq-diagnostics ping` cada 15s
- **Restart Policy:** unless-stopped

**Credenciales:**
- Usuario: `rabbit` (desde .env)
- Contraseña: `rabbitpass` (desde .env)

**Topología (provisioned desde definitions.json):**

**Exchanges:**
- `video` (direct) - Principal
- `video-dlx` (direct) - Dead letter
- `video-retry` (direct) - Reintentos

**Queues:**
- `video_tasks` - Cola principal (durable, DLX configurado)
- `video_retry_60s` - Cola de reintentos (TTL 60s)
- `video_dlq` - Dead Letter Queue

**Plugins habilitados:**
- rabbitmq_management (Management UI)
- rabbitmq_prometheus (Métricas)

**Acceso Management UI:**
- URL: http://localhost:8080/rabbitmq/
- Credenciales: rabbit / rabbitpass

---

### Worker

**Contenedor:** worker
**Imagen:** Build desde `./worker/Dockerfile`
**Tecnología:** Celery + Python 3.12 + FFmpeg
**Propósito:** Procesamiento asíncrono de videos

**Responsabilidades:**
- Consumir tareas de `video_tasks`
- Procesar videos con FFmpeg
- Actualizar estados en base de datos
- Manejar reintentos y errores

**Configuración:**
- **Red:** internal
- **Volúmenes:**
  - `./worker:/app`
  - `./core/storage:/app/storage` (compartido con API)
  - `./worker/assets:/app/assets:ro` (marca de agua, cortinillas)
- **Comando:** `celery -A celery_app worker --loglevel=INFO`
- **Restart Policy:** unless-stopped

**Dependencias:**
- rabbitmq (health check)
- anb_api (started)

**Transformaciones de video:**
1. Recorte a máximo 30 segundos
2. Normalización a 720p (16:9)
3. Eliminación de audio
4. Aplicación de marca de agua
5. Inclusión de cortinillas (intro/outro)

**Configuración de Celery:**
- Broker: RabbitMQ (amqp://rabbit:rabbitpass@rabbitmq:5672//)
- Backend: rpc://
- Acks late: True (recomendado)
- Prefetch multiplier: 1 (recomendado)

---

## Capa 5: Almacenamiento

### Base de Datos (Auth)

**Contenedor:** anb-auth-db
**Imagen:** postgres:15-alpine
**Puerto Interno:** 5432
**Propósito:** Base de datos del servicio de autenticación

**Configuración:**
- **Red:** internal
- **Volumen:** `postgres_data:/var/lib/postgresql/data`
- **Health Check:** `pg_isready` cada 10s
- **Restart Policy:** unless-stopped

**Variables de Entorno:**
- `POSTGRES_USER` - Usuario de PostgreSQL (desde .env)
- `POSTGRES_PASSWORD` - Contraseña (desde .env)
- `POSTGRES_DB` - Nombre de base de datos (desde .env)

**Tablas:**
- users
- sessions
- refresh_tokens
- groups, permissions (no usadas en Entrega 1)

**Acceso:** Solo interno (servicios en red `internal`)

---

### Base de Datos (Core)

**Contenedor:** anb-core-db
**Imagen:** postgres:15-alpine
**Puertos:** 5432:5432 (expuesto externamente)
**Propósito:** Base de datos principal (videos, votos)

**Configuración:**
- **Redes:** internal, public
- **Volumen:** `postgres_core_data:/var/lib/postgresql/data`
- **Health Check:** `pg_isready` cada 10s
- **Restart Policy:** unless-stopped

**Variables de Entorno:**
- `POSTGRES_USER` - Usuario de PostgreSQL (desde .env)
- `POSTGRES_PASSWORD` - Contraseña (desde .env)
- `POSTGRES_DB` - Nombre de base de datos (desde .env)

**Tablas:**
- videos
- votes

**Acceso:**
- Interno: Servicios en red `internal`
- Externo: Puerto 5432 expuesto (para herramientas de BD)

---

## Capa 6: Observabilidad

### Monitores de recursos

**Componente:** cAdvisor
**Contenedor:** cadvisor
**Imagen:** gcr.io/cadvisor/cadvisor:latest
**Puerto Interno:** 8080
**Propósito:** Métricas de contenedores Docker

**Volúmenes:**
- `/:/rootfs:ro`
- `/var/run:/var/run:ro`
- `/sys:/sys:ro`
- `/var/lib/docker/:/var/lib/docker:ro`

**Métricas expuestas:**
- CPU usage por contenedor
- Memory usage y límites
- Network I/O
- Disk I/O

---

### Monitores de logs

**Componente:** Promtail + Loki

#### Promtail
**Contenedor:** promtail
**Imagen:** grafana/promtail:2.9.4
**Propósito:** Recolección de logs de contenedores

**Volúmenes:**
- `./observability/promtail/config.yml:/etc/promtail/config.yml:ro`
- `/var/log:/var/log:ro`
- `/var/lib/docker/containers:/var/lib/docker/containers:ro`
- `/var/run/docker.sock:/var/run/docker.sock:ro`

**Configuración:**
- Recolección automática de logs de Docker
- Labels: container_name, source, compose_service
- Envío a Loki

#### Loki
**Contenedor:** loki
**Imagen:** grafana/loki:2.9.4
**Puerto Interno:** 3100
**Propósito:** Agregación y almacenamiento de logs

**Volúmenes:**
- `./observability/loki/config.yml:/etc/loki/config.yml:ro`
- `loki_data:/loki`

**Configuración:**
- Retención configurable
- Compactación automática
- Indexación por labels

---

### Exportadores de Métricas

#### nginx-exporter
**Contenedor:** nginx-exporter
**Imagen:** nginx/nginx-prometheus-exporter:0.11.0
**Puerto Interno:** 9113
**Scrape URL:** http://nginx:80/nginx_status

**Métricas:**
- Requests totales
- Conexiones activas
- Upstream status

#### pg-exporter-auth
**Contenedor:** pg-exporter-auth
**Imagen:** prometheuscommunity/postgres-exporter:v0.15.0
**Puerto Interno:** 9187
**Target:** anb-auth-db

**Métricas:**
- Conexiones activas
- Queries por segundo
- Cache hit ratio

#### pg-exporter-core
**Contenedor:** pg-exporter-core
**Imagen:** prometheuscommunity/postgres-exporter:v0.15.0
**Puerto Interno:** 9187
**Target:** anb-core-db

**Métricas:**
- Conexiones activas
- Queries por segundo
- Tamaño de tablas

---

### Sistema de Monitoreo

#### Prometheus
**Contenedor:** prometheus
**Imagen:** prom/prometheus:latest
**Puerto Interno:** 9090
**Propósito:** Recolección y almacenamiento de métricas

**Volumen:**
- `./observability/prometheus/prometheus.yml:/etc/prometheus/prometheus.yml:ro`

**Configuración:**
- Scrape interval: 15s
- Evaluation interval: 30s

**Targets:**
- prometheus:9090 (self)
- nginx-exporter:9113
- rabbitmq:15692
- pg-exporter-auth:9187
- pg-exporter-core:9187
- anb_api:8000 (/metrics)
- cadvisor:8080

#### Grafana
**Contenedor:** grafana
**Imagen:** grafana/grafana:11.2.0
**Puerto Interno:** 3000
**Acceso:** http://localhost:8080/grafana/

**Volúmenes:**
- `./observability/grafana/provisioning:/etc/grafana/provisioning:ro`
- `grafana_data:/var/lib/grafana`

**Credenciales:** admin / admin

**Datasources pre-configurados:**
- Prometheus
- Loki

**Funcionalidades:**
- Dashboards personalizados
- Alertas
- Exploración de métricas
- Consulta de logs

---

## Redes Docker

### Red Pública (anb-public)
**Tipo:** Bridge
**Propósito:** Conectar servicios que necesitan acceso externo

**Servicios:**
- nginx (gateway)
- anb-core-db (acceso directo a BD)

### Red Interna (anb-internal)
**Tipo:** Bridge (internal: true)
**Propósito:** Comunicación entre servicios
**Seguridad:** Sin acceso externo

**Servicios:** Todos los 15 contenedores

---

## Volúmenes Persistentes

| Volumen | Tipo | Propósito |
|---------|------|-----------|
| `rabbitmq_data` | Named volume | Persistencia de colas RabbitMQ |
| `postgres_data` | Named volume | Base de datos Auth |
| `postgres_core_data` | Named volume | Base de datos Core |
| `grafana_data` | Named volume | Dashboards y configuraciones Grafana |
| `loki_data` | Named volume | Logs agregados |
| `./core/storage` | Bind mount | Archivos de videos (compartido API + Worker) |
| `./nginx/nginx.conf` | Bind mount | Configuración de Nginx |
| `./rabbitmq/definitions.json` | Bind mount | Topología de RabbitMQ |
| `./worker/assets` | Bind mount | Assets de procesamiento (marca de agua) |

---

## Flujo de Comunicación

### 1. Request de Cliente → API

```
Cliente → Nginx:8080
    → /api/* → anb_api:8000 (internal)
    → /auth/* → anb-auth-service:8000 (internal)
```

### 2. Upload de Video

```
Cliente → POST /api/videos/upload
    → Nginx → anb_api
    → Guardar en ./core/storage
    → Publicar mensaje a RabbitMQ (video_tasks)
    → Worker consume mensaje
    → Procesar video con FFmpeg
    → Actualizar estado en anb-core-db
```

### 3. Autenticación

```
Cliente → POST /auth/api/v1/login
    → Nginx → anb-auth-service
    → Consultar anb-auth-db
    → Generar JWT
    → Crear session en anb-auth-db
    → Retornar access_token + refresh_token
```

### 4. Observabilidad

```
Servicios → Exponen métricas
    → Prometheus scrape cada 15s
    → Almacenar en Prometheus
    → Visualizar en Grafana

Contenedores → Logs stdout/stderr
    → Docker → /var/lib/docker/containers
    → Promtail recolecta
    → Enviar a Loki
    → Consultar desde Grafana
```

---

## Dependencias entre Servicios

```
nginx
├── depends_on: anb_api (healthy)
├── depends_on: anb-auth-service (healthy)
├── depends_on: rabbitmq (healthy)
└── depends_on: grafana (started)

anb_api
├── depends_on: anb-core-db (healthy)
├── depends_on: anb-auth-db (healthy)
└── depends_on: rabbitmq (healthy)

anb-auth-service
└── depends_on: anb-auth-db (healthy)

worker
├── depends_on: rabbitmq (healthy)
└── depends_on: anb_api (started)

prometheus
├── depends_on: rabbitmq (started)
├── depends_on: anb-auth-db (started)
└── depends_on: anb-core-db (started)

grafana
└── depends_on: prometheus (started)

promtail
└── depends_on: loki (started)
```

---

## Health Checks

Todos los servicios críticos implementan health checks:

| Servicio | Tipo | Endpoint/Comando | Intervalo | Timeout | Retries | Start Period |
|----------|------|------------------|-----------|---------|---------|--------------|
| anb_api | HTTP | GET /health | 15s | 5s | 5 | 25s |
| anb-auth-service | HTTP | GET /auth/api/v1/status | 15s | 5s | 5 | 25s |
| rabbitmq | CMD | rabbitmq-diagnostics ping | 15s | 5s | 5 | - |
| anb-auth-db | CMD | pg_isready | 10s | 5s | 10 | - |
| anb-core-db | CMD | pg_isready | 10s | 5s | 10 | 25s |

---

## Escalabilidad

### Escalado Horizontal

**Worker:**
```bash
docker compose up -d --scale worker=3
```

**Configuración:**
- RabbitMQ distribuye tareas entre workers
- Volumen compartido de storage
- Sin estado en worker (stateless)

### Escalado Vertical

Límites de recursos configurables por servicio en compose.yaml (actualmente sin límites).

---

## Seguridad

### Aislamiento de Red
- Red interna sin acceso externo
- Solo Nginx expuesto (puerto 8080)
- Servicios internos no accesibles directamente

### Nginx Hardening
- Filesystem read-only
- tmpfs para directorios temporales
- no-new-privileges habilitado

### Credenciales
- Variables de entorno (.env)
- Secretos no hardcodeados
- Configuración por entorno

---

## Comandos de Despliegue

### Levantar el Sistema

```bash
# Levantar todos los servicios
docker compose up -d

# Verificar estado
docker compose ps

# Ver logs
docker compose logs -f
```

### Detener el Sistema

```bash
# Detener servicios (mantiene volúmenes)
docker compose down

# Detener y eliminar volúmenes
docker compose down -v
```

### Reconstruir Servicios

```bash
# Reconstruir servicios modificados
docker compose up -d --build

# Forzar reconstrucción completa
docker compose up -d --build --force-recreate
```

---

## Archivo de Configuración

**Archivo principal:** [compose.yaml](https://github.com/danrulloa/misw4204-2025-15-desarrollo-de-sw-en-la-nube/blob/main/compose.yaml)

**Total de servicios:** 15 contenedores
**Redes:** 2 (public, internal)
**Volúmenes:** 5 named volumes + múltiples bind mounts
```