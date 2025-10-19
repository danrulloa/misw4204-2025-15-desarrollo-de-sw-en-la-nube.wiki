# Arquitectura - Descripción General

El sistema ANB Rising Stars Showcase está construido con una arquitectura de microservicios orquestados con Docker Compose. Esta página describe las decisiones de diseño, patrones arquitectónicos y componentes del sistema.

---

## Resumen Ejecutivo

- **Tipo de Arquitectura:** Microservicios
- **Orquestación:** Docker Compose
- **Servicios Totales:** 15 contenedores
- **Redes:** 2 (pública e interna)
- **Volúmenes Persistentes:** 5

---

## Componentes del Sistema

### Servicios de Aplicación

#### 1. API Principal (anb_api)
- **Tecnología:** FastAPI + Python 3.12
- **Puerto Interno:** 8000
- **Propósito:** API REST principal para gestión de videos y votaciones

**Responsabilidades:**
- Gestión de videos (upload, consulta, eliminación)
- Sistema de votación pública
- Rankings dinámicos
- Publicación de tareas de procesamiento en RabbitMQ
- Exposición de métricas en `/metrics`

**Dependencias:**
- anb-core-db (PostgreSQL)
- anb-auth-db (PostgreSQL - para validación de tokens)
- rabbitmq (para encolar tareas)

**Health Check:** `GET /health` cada 15 segundos

#### 2. Servicio de Autenticación (anb-auth-service)
- **Tecnología:** FastAPI + Python 3.12
- **Puerto Interno:** 8000
- **Propósito:** Gestión de usuarios, autenticación y tokens JWT

**Responsabilidades:**
- Registro de usuarios
- Login con JWT
- Refresh tokens
- Validación de sesiones

**Dependencias:**
- anb-auth-db (PostgreSQL)

**Health Check:** `GET /auth/api/v1/status` cada 15 segundos

#### 3. Worker de Procesamiento (worker)
- **Tecnología:** Celery + Python 3.12 + FFmpeg
- **Propósito:** Procesamiento asíncrono de videos

**Responsabilidades:**
- Recorte de videos a máximo 30 segundos
- Normalización a 720p (16:9)
- Eliminación de audio
- Aplicación de marca de agua
- Inclusión de cortinillas (intro/outro)
- Actualización de estado en base de datos

**Dependencias:**
- rabbitmq (consumo de tareas)
- anb-core-db (actualización de estados)

**Comando:** `celery -A celery_app worker --loglevel=INFO`

**Volúmenes Compartidos:**
- `./core/storage:/app/storage` - Acceso a videos
- `./worker/assets:/app/assets:ro` - Assets de marca de agua y cortinillas

### Bases de Datos

#### 4. PostgreSQL Auth (anb-auth-db)
- **Imagen:** postgres:15-alpine
- **Propósito:** Base de datos del servicio de autenticación

**Configuración:**
- Puerto interno: 5432
- Volumen: `postgres_data`
- Health check: `pg_isready` cada 10 segundos

#### 5. PostgreSQL Core (anb-core-db)
- **Imagen:** postgres:15-alpine
- **Propósito:** Base de datos principal (videos, votos, players)

**Configuración:**
- Puerto: 5432:5432 (expuesto para acceso externo)
- Volumen: `postgres_core_data`
- Redes: `internal` y `public`
- Health check: `pg_isready` cada 10 segundos

### Message Broker

#### 6. RabbitMQ
- **Imagen:** rabbitmq:3.10-management
- **Propósito:** Broker de mensajes para tareas asíncronas

**Características:**
- Management UI en puerto 15672
- Colas durables con dead-letter queuing
- Definiciones provisioned desde `rabbitmq/definitions.json`
- Credenciales: rabbit / rabbitpass

**Topología (ver [ARQUITECTURA_RABBITMQ.md](https://github.com/danrulloa/misw4204-2025-15-desarrollo-de-sw-en-la-nube/blob/main/rabbitmq/ARQUITECTURA_RABBITMQ.md)):**
- Exchange `video` (direct) - Principal
- Exchange `video-dlx` (direct) - Dead letter
- Exchange `video-retry` (direct) - Reintentos
- Queue `video_tasks` - Cola principal
- Queue `video_retry_60s` - Cola de reintentos (TTL 60s)
- Queue `video_dlq` - Dead Letter Queue

**Health Check:** `rabbitmq-diagnostics ping` cada 15 segundos

### Infraestructura

#### 7. Nginx (nginx-proxy)
**Imagen:** nginx:1.25-alpine
**Puerto:** 8080:80 (único puerto expuesto externamente)
**Propósito:** Reverse proxy y gateway de la aplicación

**Configuración:**
- Read-only filesystem (tmpfs para cache)
- Security: `no-new-privileges:true`
- Client max body size: 100MB (para videos)
- Timeouts extendidos: 600s (procesamiento)

**Upstreams Configurados:**
```
api_upstream       -> anb_api:8000
auth_upstream      -> anb-auth-service:8000
rmq_mgmt_upstream  -> rabbitmq:15672
grafana_upstream   -> grafana:3000
```

**Rutas:**
- `/api/*` → API Core
- `/auth/*` → Auth Service
- `/rabbitmq/*` → RabbitMQ Management
- `/grafana/*` → Grafana
- `/nginx-health` → Health check de Nginx
- `/nginx_status` → Stub status para métricas

**Redes:** `internal` y `public`

### Observabilidad

#### 8. Prometheus
**Imagen:** prom/prometheus:latest
**Propósito:** Recolección de métricas

**Targets Configurados:**
- prometheus:9090 (self)
- nginx-exporter:9113
- rabbitmq:15692
- pg-exporter-auth:9187
- pg-exporter-core:9187
- anb_api:8000 (endpoint `/metrics`)

**Scrape Interval:** 15s
**Evaluation Interval:** 30s

#### 9. Grafana
**Imagen:** grafana/grafana:11.2.0
**Puerto Interno:** 3000
**Acceso:** http://localhost:8080/grafana/

**Credenciales:** admin / admin

**Datasources Pre-configurados:**
- Prometheus
- Loki

**Volumen:** `grafana_data` (persistencia de dashboards)

#### 10. Loki
**Imagen:** grafana/loki:2.9.4
**Propósito:** Agregación de logs

**Configuración:** `observability/loki/config.yml`
**Volumen:** `loki_data`

#### 11. Promtail
**Imagen:** grafana/promtail:2.9.4
**Propósito:** Recolección de logs de contenedores Docker

**Volúmenes:**
- `/var/lib/docker/containers` - Logs de contenedores
- `/var/run/docker.sock` - Socket de Docker

#### 12. nginx-exporter
**Imagen:** nginx/nginx-prometheus-exporter:0.11.0
**Puerto Interno:** 9113
**Propósito:** Exportar métricas de Nginx a Prometheus

**Scrape URL:** http://nginx:80/nginx_status

#### 13. pg-exporter-auth
**Imagen:** prometheuscommunity/postgres-exporter:v0.15.0
**Puerto Interno:** 9187
**Propósito:** Exportar métricas de PostgreSQL Auth

#### 14. pg-exporter-core
**Imagen:** prometheuscommunity/postgres-exporter:v0.15.0
**Puerto Interno:** 9187
**Propósito:** Exportar métricas de PostgreSQL Core

#### 15. cAdvisor
**Imagen:** gcr.io/cadvisor/cadvisor:latest
**Puerto Interno:** 8080
**Propósito:** Métricas de contenedores Docker (CPU, memoria, red, disco)

**Volúmenes:**
- `/:/rootfs:ro`
- `/var/run:/var/run:ro`
- `/sys:/sys:ro`
- `/var/lib/docker/:/var/lib/docker:ro`

---

## Redes

### Red Pública (anb-public)
**Propósito:** Conectar servicios que necesitan acceso externo

**Servicios Conectados:**
- nginx (puerta de entrada)
- anb-core-db (acceso directo a BD)

### Red Interna (anb-internal)
**Propósito:** Comunicación entre servicios
**Configuración:** `internal: true` (sin acceso externo)

**Servicios Conectados:** Todos los 15 servicios

---

## Volúmenes Persistentes

| Volumen | Propósito | Servicio |
|---------|-----------|----------|
| `rabbitmq_data` | Persistencia de colas y mensajes | rabbitmq |
| `postgres_data` | Base de datos de autenticación | anb-auth-db |
| `postgres_core_data` | Base de datos principal | anb-core-db |
| `grafana_data` | Dashboards y configuraciones | grafana |
| `loki_data` | Logs agregados | loki |

### Volúmenes Bind Mount

| Path Local | Path Contenedor | Servicio | Propósito |
|------------|-----------------|----------|-----------|
| `./core/storage` | `/app/storage` | anb_api, worker | Archivos de videos |
| `./nginx/nginx.conf` | `/etc/nginx/nginx.conf` | nginx | Configuración del proxy |
| `./rabbitmq/definitions.json` | `/etc/rabbitmq/definitions.json` | rabbitmq | Topología de colas |
| `./worker/assets` | `/app/assets` | worker | Marca de agua y cortinillas |

---

## Patrones Arquitectónicos

### 1. Microservicios
**Decisión:** Separar responsabilidades en servicios independientes

**Ventajas:**
- Escalabilidad independiente por servicio
- Despliegue aislado
- Tecnologías específicas por servicio
- Fallas aisladas

**Servicios Identificados:**
- API Core (lógica de negocio)
- Auth Service (autenticación)
- Worker (procesamiento)

### 2. API Gateway Pattern
**Decisión:** Nginx como único punto de entrada

**Ventajas:**
- Único puerto expuesto (8080)
- SSL/TLS centralizado
- Rate limiting centralizado
- Ruteo basado en paths

### 3. Asynchronous Processing
**Decisión:** RabbitMQ + Celery para tareas pesadas

**Ventajas:**
- Procesamiento no bloqueante
- Reintentos automáticos
- Dead Letter Queue para fallos
- Escalabilidad horizontal del worker

### 4. Database per Service
**Decisión:** PostgreSQL separado para Auth y Core

**Ventajas:**
- Aislamiento de datos
- Esquemas independientes
- Escalabilidad independiente
- Sin acoplamiento de base de datos

### 5. Observability Pattern
**Decisión:** Stack completo de observabilidad

**Componentes:**
- Métricas: Prometheus + Exportadores
- Logs: Loki + Promtail
- Visualización: Grafana

**Ventajas:**
- Visibilidad completa del sistema
- Diagnóstico de problemas
- Monitoreo de performance
- Alertas proactivas

---

## Flujo de Procesamiento de Videos

1. **Upload:** Cliente sube video a `POST /api/videos/upload`
2. **Persistencia:** API guarda archivo en `./core/storage`
3. **Encolado:** API publica tarea en RabbitMQ (`video_tasks` queue)
4. **Consumo:** Worker consume mensaje de la cola
5. **Procesamiento:** Worker procesa video con FFmpeg
6. **Actualización:** Worker actualiza estado en `anb-core-db`
7. **Disponibilidad:** Video procesado disponible para votación

**Manejo de Errores:**
- Fallo temporal → `video_retry_60s` (reintento en 60s)
- Fallo definitivo → `video_dlq` (inspección manual)

---

## Health Checks

Todos los servicios críticos tienen health checks configurados:

| Servicio | Endpoint/Comando | Intervalo | Retries |
|----------|------------------|-----------|---------|
| anb_api | `GET /health` | 15s | 5 |
| anb-auth-service | `GET /auth/api/v1/status` | 15s | 5 |
| rabbitmq | `rabbitmq-diagnostics ping` | 15s | 5 |
| anb-auth-db | `pg_isready` | 10s | 10 |
| anb-core-db | `pg_isready` | 10s | 10 |

**Start Period:** 25s para servicios con inicialización lenta

---

## Seguridad

### Nginx Hardening
- Filesystem read-only
- `tmpfs` para directorios temporales
- `no-new-privileges` security option

### Redes
- Red interna sin acceso externo
- Solo Nginx en red pública
- Servicios internos no expuestos

### Credenciales
- Variables de entorno desde `.env`
- Secretos no hardcodeados
- Configuración por entorno (development/production)

---

## Escalabilidad

### Horizontal Scaling
**Worker:** Escalable añadiendo más contenedores
```bash
docker compose up -d --scale worker=3
```

**Configuración Recomendada:**
- `worker_prefetch_multiplier = 1` (evita acaparar tareas)
- `task_acks_late = True` (ack después de completar)

### Vertical Scaling
Límites de recursos configurables en `compose.yaml` (actualmente sin límites)

---

## Decisiones de Diseño

### ¿Por qué Docker Compose y no Kubernetes?
- Proyecto académico con enfoque en aprendizaje
- Simplicidad de despliegue local
- Menor complejidad operacional
- Suficiente para cargas moderadas

### ¿Por qué FastAPI?
- Performance superior (async/await)
- Validación automática con Pydantic
- Documentación OpenAPI automática
- Tipado estático

### ¿Por qué RabbitMQ y no Redis/SQS?
- Dead Letter Queues nativas
- Management UI integrado
- Colas durables
- Soporte robusto de Celery

### ¿Por qué PostgreSQL y no MongoDB?
- Datos relacionales (videos ↔ votos ↔ jugadores)
- Integridad referencial
- ACID transactions
- Queries complejas (rankings)

---

## Recursos Adicionales

- [Modelo de Datos](Arquitectura-Modelo-de-Datos) - ERD y entidades
- [Modelo de Despliegue](Arquitectura-Modelo-de-Despliegue) - Diagrama de contenedores
- [Diagrama de Componentes](Arquitectura-Diagrama-de-Componentes) - Interacciones entre servicios
- [Arquitectura de RabbitMQ](https://github.com/danrulloa/misw4204-2025-15-desarrollo-de-sw-en-la-nube/blob/main/rabbitmq/ARQUITECTURA_RABBITMQ.md) - Detalle de topología de colas
- [compose.yaml](https://github.com/danrulloa/misw4204-2025-15-desarrollo-de-sw-en-la-nube/blob/main/compose.yaml) - Configuración completa
```