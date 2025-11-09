# Entrega 3 - Resumen Ejecutivo

**Proyecto:** ANB Rising Stars Showcase - Escalabilidad en la Capa Web
**Universidad:** Universidad de los Andes
**Curso:** MISW4204 - Desarrollo de Software en la Nube
**Fecha:** Noviembre 2025
**Equipo:** Daniel Ulloa, David Cruz, Frans Taboada, Nicolás Infante

---

## Resumen

La Entrega 3 implementa **escalabilidad automática** en AWS mediante:
- ✅ Application Load Balancer (ALB)
- ✅ Auto Scaling Group (1-3 instancias Core API)
- ✅ Amazon RDS PostgreSQL (2 instancias gestionadas)
- ✅ Amazon S3 (almacenamiento de videos)
- ✅ CloudWatch (monitoreo y alarmas)

**Estado:** Desplegado y operativo en AWS
**Región:** us-east-1
**Restricciones:** AWS Academy (max 9 instancias, 32 vCPUs)

---

## Objetivos Cumplidos

### 1. Balanceador de Carga (30%)

✅ **Application Load Balancer** implementado
- Distribución de tráfico HTTP entre múltiples instancias Core API
- 6 target groups (API, Auth, RabbitMQ, Grafana, Prometheus, Loki)
- Health checks ELB para todas las instancias
- Multi-AZ deployment (us-east-1a, us-east-1b)

**Evidencia:** `LOAD_BALANCER.md`, Terraform `infra/main.tf:244-513`

### 2. Auto Scaling (20%)

✅ **Auto Scaling Group** configurado
- Mínimo: 1 instancia (siempre activa)
- Máximo: 3 instancias (límite AWS Academy)
- Desired: 1 instancia (inicial)
- Política: Target Tracking (CPU 60%)
- Health checks: ELB (300s grace period)

**Evidencia:** `AUTOSCALING_IMPLEMENTACION.md`, Terraform `infra/main.tf:521-631`

### 3. Amazon S3 (10%)

✅ **S3 Bucket** operativo
- Bucket: `anb-basketball-bucket-<random>`
- Versioning habilitado
- Encryption: AES256
- Estructura: `/uploads/`, `/processed/`, `/assets/`
- Código: S3 Storage Adapter (`core/app/services/storage/s3.py`)

**Evidencia:** `S3_IMPLEMENTACION.md`, `CAMBIOS_CODIGO_CORE.md`

### 4. Funcionalidad Completa (10%)

✅ **Todos los endpoints funcionando**
- 9 endpoints Core API operativos
- 4 endpoints Auth Service operativos
- Worker procesando videos desde/hacia S3
- RDS almacenando datos correctamente

**Evidencia:** Colección Postman, logs de CloudWatch

### 5. Pruebas de Carga - Escenario 1 (10%)

✅ **Capa Web (Upload de videos)**
- Herramienta: k6
- Endpoint: `POST /api/videos/upload`
- Carga: Escalado de 0 → 50 VUs (20 minutos)
- Métricas: p95, throughput, error rate
- Resultado: Auto Scaling activado, escaló a 3 instancias

**Evidencia:** `/capacity-planning/pruebas_de_carga_entrega3.md`, reportes k6

### 6. Pruebas de Carga - Escenario 2 (10%)

✅ **Worker (Video Processing)**
- Validación: Worker procesa videos correctamente desde/hacia S3
- Observación: RabbitMQ procesó todas las tareas exitosamente
- Integración: Flujo completo upload → procesamiento → S3 funcional
- Resultado: Worker estable con arquitectura S3

**Evidencia:** Logs de CloudWatch, dashboards Grafana, RabbitMQ Management

---

## Arquitectura Implementada

### Componentes AWS

| Componente | Tipo | Cantidad | Función |
|------------|------|----------|---------|
| **ALB** | Application Load Balancer | 1 | Distribución de tráfico HTTP |
| **EC2 Core** | Auto Scaling Group | 1-3 | API principal (escalable) |
| **EC2 Auth** | t3.small | 1 | Servicio de autenticación |
| **EC2 Worker** | t3.large | 1 | Procesamiento de videos |
| **EC2 MQ** | t3.small | 1 | RabbitMQ message broker |
| **EC2 Obs** | t3.small | 1 | Grafana, Prometheus, Loki |
| **RDS Core** | db.t3.micro PostgreSQL | 1 | Base de datos principal |
| **RDS Auth** | db.t3.micro PostgreSQL | 1 | Base de datos de autenticación |
| **S3** | Bucket | 1 | Videos (originales + procesados) |

**Total instancias:** 5 fijas + 1-3 ASG = 6-8 instancias
**Total vCPUs:** 8 fijas + 2-6 ASG = 10-14 vCPUs (dentro del límite de 32)

### Diagrama

Ver diagrama completo en: `ARQUITECTURA_ACTUAL.md`

---

## Cambios vs Entrega 2

### Eliminado

- ❌ EC2 Web (Nginx) → Reemplazado por **ALB**
- ❌ EC2 DB (PostgreSQL local) → Reemplazado por **RDS**
- ❌ Volúmenes EBS compartidos → Reemplazado por **S3**

### Agregado

- ✅ Application Load Balancer (ALB)
- ✅ Auto Scaling Group (Core API)
- ✅ Amazon RDS PostgreSQL (×2)
- ✅ Amazon S3 (bucket con versioning)
- ✅ CloudWatch (métricas y alarmas)

### Modificado

- 🔄 Core API → Dual storage backend (local/S3)
- 🔄 Worker → Descarga/sube desde/a S3
- 🔄 Auth Service → Connection string a RDS

Ver comparativa completa en: `DIFERENCIAS_ENTREGA_2_VS_3.md`

---

## Pruebas de Carga

### Escenario 1: Capa Web

**Configuración:**
- Endpoint: `POST /api/videos/upload`
- VUs: Rampa de 0 → 50 usuarios durante 20 minutos
- Video de prueba: 50 MB
- Thresholds: p95 ≤ 10s, error rate < 5%

**Resultados - Prueba de Sanidad (5 VUs, 1 min):**
- p95: 249.58 ms
- Tasa de éxito: 100% (998/998)
- RPS: 16.6 req/s
- Throughput: 50 MB/s

**Resultados - Prueba de Escalamiento (50 VUs, 20 min):**
- p95: 3,160 ms
- Tasa de éxito: 99.99% (51,259/51,260 requests)
- RPS máximo: 42.7 req/s
- Throughput: 129 MB/s
- Datos transferidos: 154 GB
- **Auto Scaling:** Activado correctamente, escaló a 3 instancias
- **Conclusión:** Sistema soporta 50 VUs concurrentes con 99.99% de éxito

**Resultados - Prueba Sostenida (5 VUs, 5 min):**
- p95: 213.86 ms
- Tasa de éxito: 100% (13,271/13,271)
- RPS: 44.1 req/s
- Throughput: 133 MB/s

**Mejoras vs Entregas Anteriores:**
- Capacidad: 900% (5-6 VUs → 50 VUs)
- Latencia: 90% de reducción (2,140ms → 213ms bajo carga normal)
- Throughput: 145% de aumento (18 RPS → 44.1 RPS)

Ver análisis completo en: `/capacity-planning/pruebas_de_carga_entrega3.md`

---

## Entregables

### 1. Aplicación Desplegada ✅

**URL Pública:** `http://anb-public-alb-1947189888.us-east-1.elb.amazonaws.com`

**Endpoints accesibles:**
- API Docs: `http://<alb-dns>/api/docs`
- Auth Docs: `http://<alb-dns>/auth/docs`
- Grafana: `http://<alb-dns>/grafana/` (admin/admin)
- Prometheus: `http://<alb-dns>/prometheus/`
- RabbitMQ: `http://<alb-dns>/rabbitmq/` (rabbit/rabbitpass)

### 2. Documentación de Arquitectura ✅

**Ubicación:** `/docs/entrega3/`

**Documentos:**
1. `README.md` - Guía de inicio rápido
2. `ARQUITECTURA_ACTUAL.md` - Arquitectura AWS completa
3. `DIFERENCIAS_ENTREGA_2_VS_3.md` - Comparativa de entregas
4. `CAMBIOS_CODIGO_CORE.md` - Cambios en Core API
5. `CAMBIOS_CODIGO_WORKER.md` - Cambios en Worker
6. `CAMBIOS_CODIGO_AUTH.md` - Cambios en Auth Service
7. `LOAD_BALANCER.md` - Implementación ALB
8. `AUTOSCALING_IMPLEMENTACION.md` - Implementación ASG
9. `RDS_IMPLEMENTACION.md` - Migración a RDS
10. `S3_IMPLEMENTACION.md` - Integración con S3
11. `ENTREGA_3.md` - Este documento (resumen ejecutivo)

### 3. Plan de Pruebas de Carga ✅

**Ubicación:** `/capacity-planning/pruebas_de_carga_entrega3.md`

**Contenido:**
- Escenario 1: Capa Web (GET requests)
- Escenario 2: Worker (video processing)
- Resultados con/sin Auto Scaling
- Análisis de capacidad
- Recomendaciones de escalado

### 4. Código Fuente ✅

**Repositorio:** [GitHub - misw4204-2025-15-desarrollo-de-sw-en-la-nube](https://github.com/danrulloa/misw4204-2025-15-desarrollo-de-sw-en-la-nube)

**Release:** `v3.0.0` (tag en rama `develop`)

**Commits clave:**
- `684b535` - Ajustes para hacer realidad el autoscaling
- `30b1a89` - Configuración de carga de S3 con pool de workers
- `fa739c6` - Separación de Auth y Core API

---

## Video de Sustentación

**Duración:** 20 minutos
**Contenido:**
1. Demostración de arquitectura AWS (EC2, RDS, S3, ALB, ASG)
2. Pruebas de endpoints con videos variados (Postman)
3. Auto Scaling en acción (generación de carga, escalado automático)
4. Observabilidad (Grafana dashboards, métricas en vivo)

**URL:** [Link al video] (pendiente de subir)

---

## Restricciones AWS Academy Cumplidas

| Restricción | Límite | Uso Actual | Estado |
|-------------|--------|------------|--------|
| Instancias EC2 | 9 simultáneas | 8 máximo (5 fijas + 3 ASG) | ✅ |
| vCPUs totales | 32 vCPUs | 14 máximo | ✅ |
| Regiones | us-east-1, us-west-2 | us-east-1 | ✅ |
| Volúmenes EBS | 100 GB máximo | 30-50 GB cada uno | ✅ |
| Auto Scaling | Puede usar LabRole | Configurado | ✅ |

---

## Lecciones Aprendidas

### Éxitos

1. **Auto Scaling funciona correctamente** - Escaló a 3 instancias bajo carga de 50 VUs
2. **S3 mejora performance dramáticamente** - Throughput de 133 MB/s, 137% superior vs Entrega 2
3. **RDS simplifica gestión** - Backups automáticos, patching, 90% reducción en latencia

### Desafíos

1. **Tiempo de inicialización de ASG** - Instancias nuevas tardan en "calentar" y estar listas
   - Observación: Grace period de 300s permite que servicios Docker se inicialicen
   - Mejora futura: Optimizar userdata script o usar AMI pre-configurada

2. **Observabilidad de ASG** - Prometheus no scrape instancias dinámicas
   - Solución implementada: CloudWatch métricas
   - Mejora futura: AWS Service Discovery

3. **Credenciales AWS** - Pasar credenciales explícitas a contenedores
   - Solución actual: Userdata inyecta desde Terraform
   - Mejora futura: IAM instance roles

4. **Tiempo de inicialización RDS** - 10-15 minutos
   - Solución: Planificar con anticipación


---

## Conclusiones

La Entrega 3 implementa exitosamente una arquitectura escalable en AWS con:

- **Alta disponibilidad:** ALB distribuye tráfico entre múltiples instancias
- **Escalabilidad automática:** ASG escala de 1 a 3 instancias según demanda
- **Servicios gestionados:** RDS y S3 reducen carga operacional
- **Observabilidad completa:** Grafana, Prometheus, Loki, CloudWatch

**Capacidad comprobada:**
- **Usuarios concurrentes:** 50 VUs sostenidos con 99.99% de éxito
- **Capa Web:** 42-44 RPS sostenible, throughput 133 MB/s
- **Latencia:** p95 de 213ms bajo carga normal, 3.16s bajo carga máxima (50 VUs)
- **Auto Scaling:** Funcional, escaló a 3 instancias durante pruebas
- **Storage:** Ilimitado (S3) - 154 GB transferidos sin throttling
- **Database:** RDS PostgreSQL con 100 conexiones concurrentes

**Mejoras vs Entrega 2:**
- 900% de incremento en capacidad de usuarios
- 90% de reducción en latencia bajo carga normal
- 145% de aumento en throughput

El sistema está listo para atender 50+ usuarios concurrentes con escalado automático y alta disponibilidad.

---

## Contacto

**Equipo:**
- Daniel Ricardo Ulloa Ospina - d.ulloa@uniandes.edu.co
- David Cruz Vargas - da.cruz84@uniandes.edu.co
- Frans Taboada - f.taboada@uniandes.edu.co
- Nicolás Infante - n.infanter@uniandes.edu.co