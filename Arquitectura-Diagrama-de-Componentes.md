El diagrama de componentes muestra la estructura lógica del sistema ANB Rising Stars Showcase organizada por capas y responsabilidades, siguiendo un enfoque de arquitectura de microservicios.

---

## Diagrama de Componentes

<img width="1660" height="1600" alt="DiagramaDespliege" src="https://github.com/user-attachments/assets/0daba615-c9e5-4b54-b692-b0980117477b" />


El diagrama presenta la arquitectura del sistema organizada en las siguientes capas:

1. **CI/CD & Calidad** - Pipeline de integración continua
2. **Observabilidad** - Monitoreo y análisis
3. **Capa de Borde** - API Gateway y rate limiting
4. **Backend** - Servicios de aplicación
5. **Mensajería/Orquestación** - Procesamiento asíncrono
6. **Almacenamiento** - Persistencia de datos

---

## Capa: CI/CD & Calidad

### Repositorio de código
**Componente:** GitHub Repository
**Tecnología:** Git / GitHub
**Responsabilidad:** Control de versiones y gestión de código fuente

**Funcionalidades:**
- Almacenamiento centralizado del código
- Gestión de ramas (Git Flow)
- Pull Requests y Code Reviews
- Integración con GitHub Actions

---

### Runners
**Componente:** GitHub Actions / GitLab CI Runners
**Tecnología:** GitHub Actions / GitLab CI
**Responsabilidad:** Ejecución de pipelines CI/CD

**Tareas automatizadas:**
- Ejecución de tests unitarios
- Construcción de imágenes Docker
- Análisis de código estático
- Validación de PRs
- Despliegue continuo

---

### Revisor de código estático
**Componente:** SonarQube
**Tecnología:** SonarQube / SonarCloud
**Responsabilidad:** Análisis de calidad de código

**Métricas evaluadas:**
- Cobertura de pruebas (coverage > 80%)
- Bugs y vulnerabilidades
- Code smells
- Duplicación de código
- Complejidad ciclomática
- Quality Gates

---

### Generación de carga
**Componente:** k6 Load Testing
**Tecnología:** Grafana k6
**Responsabilidad:** Pruebas de rendimiento y carga

**Escenarios de prueba:**
- Pruebas de smoke (verificación básica)
- Pruebas de carga (usuarios concurrentes)
- Pruebas de estrés (límites del sistema)
- Pruebas de picos (spike testing)

**Métricas medidas:**
- Throughput (req/s)
- Latencia (p95, p99)
- Tasa de errores
- Utilización de recursos

---

### Repositorio de imágenes
**Componente:** Docker Registry
**Tecnología:** Docker Hub / GitHub Container Registry
**Responsabilidad:** Almacenamiento de imágenes Docker

**Imágenes almacenadas:**
- `anb_api` - API Core
- `anb-auth-service` - Servicio de autenticación
- `worker` - Worker de procesamiento

**Características:**
- Versionado semántico (tags)
- Imágenes multi-arquitectura (opcional)
- Escaneo de vulnerabilidades
- Caché de layers

---

## Capa: Observabilidad

### Monitores de recursos
**Componente:** cAdvisor
**Tecnología:** Google cAdvisor
**Responsabilidad:** Métricas de contenedores Docker

**Métricas recolectadas:**
- CPU usage por contenedor
- Memory usage y límites
- Network I/O
- Disk I/O
- Filesystem usage

**Integración:**
- Exporta métricas a Prometheus
- Formato: Prometheus metrics

---

### Monitores de logs
**Componente:** Promtail + Loki
**Tecnología:** Grafana Loki + Promtail
**Responsabilidad:** Agregación y consulta de logs

**Promtail:**
- Recolección de logs de contenedores Docker
- Parsing y etiquetado automático
- Envío a Loki vía HTTP

**Loki:**
- Almacenamiento eficiente de logs
- Indexación por labels
- Consultas con LogQL
- Retención configurable

**Labels aplicados:**
- `container_name`
- `compose_service`
- `source`
- `filename`

---

## Capa: Capa de Borde

### API Gateway
**Componente:** Nginx Reverse Proxy
**Tecnología:** Nginx 1.25-alpine
**Responsabilidad:** Punto de entrada único y enrutamiento

**Funcionalidades:**
- Reverse proxy
- Load balancing (upstream)
- Rate limiting (TLS, CORS configurables)
- Health checks
- Caching estático

**Rutas configuradas:**

| Prefijo | Upstream | Puerto | Servicio |
|---------|----------|--------|----------|
| `/api/*` | anb_api | 8000 | Core API |
| `/auth/*` | anb-auth-service | 8000 | Auth Service |
| `/rabbitmq/*` | rabbitmq | 15672 | RabbitMQ Management |
| `/grafana/*` | grafana | 3000 | Grafana |

**Configuración de seguridad:**
- Client max body size: 100MB
- Read/write timeouts: 600s
- Keepalive connections
- Header sanitization

**Acceso externo:** Puerto 8080 (HTTP)

---

## Capa: Backend

### Autenticación / Autorización
**Componente:** Auth Service
**Tecnología:** FastAPI + Python 3.12
**Responsabilidad:** Gestión de usuarios, sesiones y tokens

**Endpoints:**
- `POST /auth/api/v1/signup` - Registro de usuarios
- `POST /auth/api/v1/login` - Autenticación
- `POST /auth/api/v1/refresh` - Refresh de tokens
- `GET /auth/api/v1/status` - Health check

**Funcionalidades:**
- Registro de jugadores
- Login con credenciales
- Generación de JWT (access + refresh tokens)
- Validación de sesiones
- Gestión de permisos (futuro)

**Base de datos:** PostgreSQL (anb-auth-db)

**Seguridad:**
- Passwords hasheados (bcrypt)
- JWT con expiración configurable
- Refresh token rotation
- Rate limiting (via Nginx)

---

### Core REST API
**Componente:** Core API
**Tecnología:** FastAPI + Python 3.12
**Responsabilidad:** Lógica de negocio principal

**Módulos:**
- **Videos:** CRUD de videos de jugadores
- **Votación:** Sistema de votos públicos
- **Rankings:** Clasificación de jugadores
- **Jobs:** Publicación de tareas asíncronas

**Endpoints principales:**
- `POST /api/videos/upload` - Upload de videos
- `GET /api/videos` - Listar videos del usuario
- `GET /api/videos/{id}` - Detalle de video
- `DELETE /api/videos/{id}` - Eliminar video
- `GET /api/public/videos` - Videos públicos
- `POST /api/public/videos/{id}/vote` - Votar por video
- `GET /api/public/rankings` - Rankings de jugadores

**Base de datos:** PostgreSQL (anb-core-db)

**Integraciones:**
- Auth Service (validación de JWT)
- RabbitMQ (publicación de tareas)
- Storage local (archivos de video)

**Observabilidad:**
- Endpoint `/metrics` (Prometheus)
- Endpoint `/health` (Health check)
- Logs estructurados (JSON)

---

## Capa: Mensajería / Orquestación

### Worker
**Componente:** Celery Worker
**Tecnología:** Celery + Python 3.12 + FFmpeg
**Responsabilidad:** Procesamiento asíncrono de videos

**Tareas:**
- `process_video` - Procesar video completo
  - Recorte a máximo 30 segundos
  - Normalización a 720p (16:9)
  - Eliminación de audio
  - Aplicación de marca de agua
  - Inclusión de cortinillas (intro/outro)
  - Actualización de estado en BD

**Configuración:**
- Concurrency: 1-4 workers (escalable)
- Prefetch multiplier: 1
- Acks late: True
- Max retries: 3
- Backoff: Exponencial

**Assets utilizados:**
- `anb_logo.png` - Marca de agua
- `intro.mp4` - Cortinilla de apertura
- `outro.mp4` - Cortinilla de cierre

**Storage compartido:**
- `/app/storage/original` - Videos originales
- `/app/storage/processed` - Videos procesados

---

### Cola de mensajería
**Componente:** RabbitMQ
**Tecnología:** RabbitMQ 3.10 + Management
**Responsabilidad:** Message broker para tareas asíncronas

**Topología:**

**Exchanges:**
- `video` (direct) - Exchange principal
- `video-dlx` (direct) - Dead Letter Exchange
- `video-retry` (direct) - Exchange de reintentos

**Queues:**
- `video_tasks` - Cola principal
  - Durable: true
  - DLX: video-dlx
  - DLQ: video_dlq
- `video_retry_60s` - Cola de reintentos (TTL 60s)
- `video_dlq` - Dead Letter Queue

**Routing:**
- `video.process` → `video_tasks`
- `video.retry` → `video_retry_60s`
- `video.failed` → `video_dlq`

**Plugins habilitados:**
- `rabbitmq_management` - Management UI
- `rabbitmq_prometheus` - Métricas

**Acceso:**
- AMQP: Puerto 5672 (interno)
- Management UI: http://localhost:8080/rabbitmq/
- Credenciales: rabbit / rabbitpass

**Monitoring:**
- Métricas exportadas a Prometheus (puerto 15692)
- Dashboard en Grafana

---

## Capa: Almacenamiento

### Base de Datos
**Componente:** PostgreSQL (2 instancias)
**Tecnología:** PostgreSQL 15-alpine
**Responsabilidad:** Persistencia de datos

**Instancia 1: anb-auth-db**
- **Propósito:** Base de datos de autenticación
- **Tablas:**
  - `users` - Usuarios registrados
  - `sessions` - Sesiones activas
  - `refresh_tokens` - Refresh tokens
- **Puerto:** 5432 (interno)
- **Volumen:** `postgres_data`

**Instancia 2: anb-core-db**
- **Propósito:** Base de datos principal
- **Tablas:**
  - `videos` - Videos de jugadores
  - `votes` - Votos públicos
- **Puerto:** 5432 (expuesto externamente)
- **Volumen:** `postgres_core_data`

**Características:**
- Health checks: `pg_isready`
- Backups: Volúmenes persistentes
- Conexión pooling: Configurado en aplicaciones
- Monitoring: pg_exporter → Prometheus

**Métricas monitoreadas:**
- Conexiones activas
- Queries por segundo
- Cache hit ratio
- Tamaño de tablas
- Replication lag (futuro)

---

## Interacciones entre Componentes

### Flujo de Autenticación

```
Cliente
  → Nginx (8080)
  → Auth Service
  → PostgreSQL Auth
  ← JWT Token
```

### Flujo de Upload de Video

```
Cliente
  → Nginx (8080)
  → Core API (valida JWT con Auth DB)
  → Guardar archivo en storage
  → Publicar mensaje en RabbitMQ
  → Worker consume mensaje
  → Procesar video con FFmpeg
  → Actualizar estado en PostgreSQL Core
```

### Flujo de Votación

```
Cliente
  → Nginx (8080)
  → Core API (valida JWT)
  → Validar unicidad de voto
  → Guardar voto en PostgreSQL Core
  ← Confirmación
```

### Flujo de Observabilidad

```
Contenedores
  → Logs → Promtail → Loki → Grafana
  → Métricas → Exporters → Prometheus → Grafana
```

---

## Patrones de Diseño Implementados

### Arquitectura de Microservicios
- Separación de responsabilidades
- Servicios independientes
- Comunicación vía HTTP/AMQP
- Bases de datos por servicio

### API Gateway Pattern
- Nginx como punto de entrada único
- Enrutamiento centralizado
- Rate limiting y seguridad
- Health checks agregados

### Asynchronous Processing Pattern
- Tareas largas en background
- Message broker (RabbitMQ)
- Worker pool escalable
- Retry logic con backoff

### Repository Pattern
- Abstracción de acceso a datos
- Modelos de dominio separados
- Migraciones versionadas

### Observer Pattern (Observability)
- Métricas push/pull
- Logs centralizados
- Dashboards en tiempo real
- Alertas (futuro)

---

## Escalabilidad

### Escalado Horizontal

**Workers:**
```bash
docker compose up -d --scale worker=5
```

**API Core (con load balancer):**
- Nginx upstream con múltiples backends
- Sticky sessions (si es necesario)
- Health checks automáticos

### Escalado Vertical

- Ajuste de recursos por contenedor (CPU/Memory limits)
- Optimización de connection pools
- Tuning de bases de datos

---

## Seguridad

### Autenticación y Autorización
- JWT con expiración
- Refresh tokens
- Middleware de validación

### Aislamiento de Red
- Red interna (anb-internal)
- Red pública (anb-public)
- Solo Nginx expuesto externamente

### Hardening de Contenedores
- Imágenes alpine (mínimas)
- Filesystem read-only (Nginx)
- No-new-privileges
- Health checks

### Gestión de Secretos
- Variables de entorno (.env)
- No hardcoded secrets
- Credenciales rotables

---

## Tecnologías y Versiones

| Componente | Tecnología | Versión |
|------------|------------|---------|
| API Core | FastAPI | - |
| Auth Service | FastAPI | - |
| Worker | Celery | - |
| Language | Python | 3.12 |
| Gateway | Nginx | 1.25-alpine |
| Message Broker | RabbitMQ | 3.10-management |
| Database | PostgreSQL | 15-alpine |
| Monitoring | Prometheus | latest |
| Logs | Loki | 2.9.4 |
| Dashboards | Grafana | 11.2.0 |
| Container Metrics | cAdvisor | latest |
| Video Processing | FFmpeg | (in worker) |