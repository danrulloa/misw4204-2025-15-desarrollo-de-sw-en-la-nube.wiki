---
# Arquitectura
### --> ¡¡OJO: PARA VER MEJOR los DIAGRAMA ES MEJOR ABRIR EN NUEVA PESTAÑA!!<--
## Diagrama de Despliegue

<img width="1200" height="560" alt="XLR1Rjj64BtpAmRk8P9gcvQK1e415w4anXKWMpOfnqKXe5YHOteRQfVUNKf9Ym3jF_JKIyyzz5Jqqgl_95_IMOeYHLTmOOkWTkRjUpExCwCtsZ1bycNg66vI15yOXGc3Fdp--LSOeSvIZacEW0Aysn1QtcG0Nu8_xC60HUzHnF2XLoxSIlKU5NpeqlTW5D8pxDl7TTYUY-b2ergn1KzvpE9Jy9RiHobWcCeylcKckdSS_PwB" src="https://github.com/user-attachments/assets/a773660f-4319-4851-aecb-6fae91595a0a" />

## Diagrema de arquitectura (Flujo)

<img width="1200" height="532" alt="RLJHRjiu47pNLopo4WbrO2E-0eS2FjIHtS286ojMNBy4E53YMc5AaIf9EGcA_FkjgCg9hNkJk3F3sS4klrh7ZAjB6JZX9C9CiCAmaW57OEPNBHpchZOCBk2Rh9yqX7Fb31OCnb4GiDffLPSP6lhEdJOGIu7A4TT270IPVe6pwJQ5S8s5q2ew2m0gkb3aecBAKN5v1U6qggJ8cIC4B3NZSCKaKpcQwAmH8WpHlDQF96uaJaIk" src="https://github.com/user-attachments/assets/3838beb0-c6cd-4138-bc66-0eb07adc1cff" />

## Diagrama de componentes

<img width="1200" height="560" alt="TLN1Sjis4BtZAtPyQAKsBcV2zk99FP4erir4QMXHYGvLfxCYLpHi4k00e58davcU-W7j5xIt7dhg9_XFyYLPaB9CUIGT963txLliMs3rt3eqhgbAuQGh2Q8l8lZq-ryGwQhMYfGZ2xUyKvGvRNWpY9KpL224Jq2lB9aDhcGfSypF82frao_GPLT38UoDL3KQhC1UOQxVILN06ajBFKzsdoLrjvpSS19KHKb2e4y79r4fsKid" src="https://github.com/user-attachments/assets/c518a71d-7003-4f27-8979-859bba95103b" />

---


# Arquitectura – Comparativo y Diagramas (Entrega 1 vs Entrega 3 en AWS)
**Fecha:** 2025-10-31

> Este documento resume la comparación entre la **Entrega anterior** (arquitectura local/Compose con Nginx + Celery + RabbitMQ/Redis + PostgreSQL + FS local) y la **Arquitectura actual** (AWS: ALB + EC2 en ASG + SQS + S3 + RDS + CloudWatch). Incluye análisis por vistas (Despliegue, Flujo, Componentes) y los diagramas en **PlantUML** listos para renderizar.
---

## 1. Comparativo por vista

### 1.1 Vista de Despliegue (Infraestructura)

**Antes (Entrega 1 – local/Compose)**
- Exposición: **Nginx** → API FastAPI.
- Compute: 1–N contenedores **API**/**Worker** (escalado manual con Compose).
- Broker/Cola: **RabbitMQ** o **Redis** (Celery).
- Base de datos: **PostgreSQL** local/contenedorizado.
- Archivos: **FS local**.
- Observabilidad: logs locales; opcional **Prometheus/Grafana**.

**Ahora (Entrega 3 – AWS)**
- Exposición: **ALB** en subred pública → **ASG (EC2)** en subredes privadas.
- Compute: **ASG** para **API** (min 2) y **Worker** (min 1), escalado automático.
- Cola: **Amazon SQS** con **DLQ** (gestionado).
- Base de datos: **Amazon RDS (PostgreSQL)**.
- Archivos: **Amazon S3** (`raw/processed`, presigned URLs).
- Observabilidad: **CloudWatch** (logs, métricas, alarmas, dashboards).

**Impacto y trade-offs**
- Escalabilidad: de manual → **automática** ✅
- Disponibilidad: de una zona → **Multi-AZ** opcional (RDS), S3 duradero ✅
- Operación del broker: de RabbitMQ autogestionado → **SQS** gestionado (menos operación) ✅
- Semántica: **SQS** *at-least-once*, sin orden → **idempotencia** obligatoria ⚠️
- Red: **NAT** para egress (ECR/S3/SQS/Updates) → considerar **VPC Endpoints** ⚠️
- Seguridad: **IAM/Secrets/KMS** mejoran postura ✅

---

### 2.2 Vista de Flujo (end-to-end)

**Antes**
1. Cliente sube archivo **a la API** (Nginx→FastAPI).
2. API guarda metadatos (PostgreSQL) y archivo (FS local).
3. API **publica tarea** (Celery→RabbitMQ/Redis).
4. **Worker** procesa (ffmpeg), guarda (FS), actualiza DB.
5. Cliente consulta estado/descarga desde API.

**Ahora**
1. Cliente inicia → API crea **presigned URL (S3)** y **job** en RDS.
2. Cliente **sube directamente** a **S3**.
3. Disparo de proceso: **S3→SQS (evento)** o **API→SQS**.
4. **Worker EC2** consume **SQS**, lee **S3 (raw)**, procesa (ffmpeg), escribe **S3 (processed)**, actualiza **RDS**, borra mensaje.
5. Cliente consulta estado → API lee RDS y devuelve **downloadUrl** (presigned).

**Mejoras / Riesgos**
- Menos carga en API (no mueve binarios grandes) ✅
- Desacople y *backpressure* con SQS ✅
- Ajustar **VisibilityTimeout** al p95 de procesamiento ⚠️
- **Idempotencia** (hash/locks/upserts) para evitar reprocesos ⚠️
- SQS no garantiza **orden**; diseñar sin dependencia de orden ⚠️

---

### 2.3 Vista de Componentes (Componente–Conector)

**Antes**
- Componentes: **Nginx**, **API** (FastAPI), **Worker** (Celery), **RabbitMQ/Redis**, **PostgreSQL**, **FS local**.
- Conectores: HTTP (Nginx→API), AMQP/Redis (Celery), SQL (PostgreSQL), FS (librería).

**Ahora**
- Componentes: **ALB**, **API (EC2/ASG)**, **Worker (EC2/ASG)**, **SQS**, **S3**, **RDS**, **CloudWatch**.
- Conectores: **HTTP/REST**, **SQS API** (Send/Receive/Delete), **S3 SDK** (Get/Put + presigned), **PostgreSQL (5432)**, evento **S3→SQS**, **CloudWatch Agent/SDK**.

**Implicaciones**
- De AMQP a SQS: cambia semántica (idempotencia, límites, sin orden).
- De FS a S3: durabilidad, lifecycle, presigned URLs (seguridad y TTL).
- De Nginx a ALB: health checks nativos, WAF opcional, target groups.
- Secretos: **IAM Roles + Secrets Manager + KMS**.

---
