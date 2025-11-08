---
# *Arquitectura Entrega 3*
### --> ¡¡OJO: PARA VER MEJOR los DIAGRAMA ES MEJOR ABRIR EN NUEVA PESTAÑA!!<--
## Diagrama de Despliegue

<img width="1250" height="1150" alt="diagrama_despliegue_entrega3" src="https://github.com/user-attachments/assets/c1310327-11ea-46f7-bc35-f0a46bf2f707" />

## Diagrema de Flujo
<img width="800" height="1250" alt="diagrama_flujo_entrega3" src="https://github.com/user-attachments/assets/bb7e76f9-d3d7-4169-a85f-72541a73e04b" />

## Diagrama de componentes
<img width="1000" height="800" alt="diagrama_componentes_entrega3" src="https://github.com/user-attachments/assets/053c07a1-7278-4217-bc4d-e7606be962fa" />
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
