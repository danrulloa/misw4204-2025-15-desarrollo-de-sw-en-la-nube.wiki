# Observabilidad

Esta página describe el stack de observabilidad del sistema ANB Rising Stars Showcase, que combina herramientas open-source (Prometheus, Grafana, Loki) con servicios de AWS (CloudWatch) para proporcionar monitoreo completo del sistema.

---

## Stack de Observabilidad

### Componentes Open-Source

**Prometheus:** Recolecta métricas de servicios mediante scraping de endpoints de métricas expuestos por componentes.

**Grafana:** Visualiza métricas y logs en dashboards interactivos, proporcionando una interfaz unificada para monitoreo.

**Loki:** Agrega logs de todos los servicios, permitiendo consultas y análisis centralizados.

**Promtail:** Recolecta logs de contenedores Docker y los envía a Loki.

### Servicios AWS (Entrega 3)

**CloudWatch:** Recolecta logs y métricas de todos los componentes AWS (EC2, RDS, ALB, S3), complementando el stack open-source.

---

## Métricas

### Prometheus (Entregas 1-3)

Prometheus scrapea métricas de los siguientes componentes:

**Auth Service:** Métricas expuestas en el puerto 8001 (`/metrics`)
- Tasa de requests por segundo
- Latencia de peticiones
- Errores de autenticación
- Tiempo de respuesta de base de datos

**RabbitMQ:** Métricas expuestas en el puerto 15692 (plugin `rabbitmq_prometheus`)
- Longitud de colas
- Tasa de mensajes procesados
- Conexiones activas
- Mensajes en dead-letter queue

**Worker:** Métricas expuestas en el puerto 9100 (node_exporter)
- Uso de CPU
- Uso de memoria
- Uso de disco
- Procesos activos

**Core API (Entrega 1-2):** Métricas expuestas en el puerto 8000 (`/metrics`)
- Tasa de requests por segundo
- Latencia de peticiones
- Errores HTTP
- Tiempo de respuesta de base de datos

**Nota:** En la Entrega 3, las instancias del Core API en el ASG no se scrapean directamente debido a sus IPs dinámicas. En su lugar, se utilizan métricas de CloudWatch.

### CloudWatch (Entrega 3)

CloudWatch recolecta métricas automáticamente de:

**EC2:**
- CPUUtilization
- NetworkIn/NetworkOut
- DiskReadOps/DiskWriteOps
- StatusCheckFailed

**RDS:**
- CPUUtilization
- DatabaseConnections
- ReadLatency/WriteLatency
- FreeStorageSpace

**ALB:**
- RequestCount
- TargetResponseTime
- HTTPCode_Target_2XX_Count
- HTTPCode_Target_5XX_Count

**S3:**
- NumberOfObjects
- BucketSizeBytes
- AllRequests

---

## Logs

### Loki (Entregas 1-3)

Loki agrega logs recolectados por Promtail de todos los servicios:

**Core API:** Logs de peticiones HTTP, errores, operaciones de base de datos.

**Auth Service:** Logs de autenticación, validación de tokens, errores de autorización.

**Worker:** Logs de procesamiento de videos, errores de FFmpeg, operaciones de S3.

**RabbitMQ:** Logs del message broker, conexiones, mensajes procesados.

### CloudWatch Logs (Entrega 3)

CloudWatch recolecta logs automáticamente de todas las instancias EC2:

**Log Groups:**
- `/aws/ec2/core-api`: Logs del Core API
- `/aws/ec2/auth`: Logs del Auth Service
- `/aws/ec2/worker`: Logs del Worker
- `/aws/ec2/rabbitmq`: Logs de RabbitMQ
- `/aws/rds/core`: Logs de la base de datos Core
- `/aws/rds/auth`: Logs de la base de datos Auth

---

## Dashboards de Grafana

### Dashboard de Salud del Sistema

Muestra el estado general del sistema:
- Estado de servicios (UP/DOWN)
- Tasa de requests por segundo
- Latencia promedio (p50, p95, p99)
- Tasa de errores

### Dashboard de Core API

Muestra métricas específicas del Core API:
- Requests por segundo
- Latencia de endpoints
- Errores HTTP (4xx, 5xx)
- Uso de CPU y memoria (CloudWatch en Entrega 3)

### Dashboard de Worker

Muestra métricas del Worker:
- Videos procesados por minuto
- Tiempo de procesamiento promedio
- Uso de CPU y memoria
- Cola de RabbitMQ

### Dashboard de Base de Datos

Muestra métricas de las bases de datos:
- Conexiones activas
- Queries por segundo
- Latencia de queries
- Uso de CPU y almacenamiento (CloudWatch en Entrega 3)

### Dashboard de RabbitMQ

Muestra métricas de RabbitMQ:
- Longitud de colas
- Mensajes procesados por segundo
- Conexiones activas
- Mensajes en dead-letter queue

---

## Acceso a Dashboards

### Entrega 1: Docker Compose Local

**Grafana:** http://localhost:8080/grafana/
- Usuario: `admin`
- Contraseña: `admin`

**Prometheus:** http://localhost:9090

**Loki:** http://localhost:3100

### Entrega 2: AWS EC2

**Grafana:** `http://<observability-instance-ip>:3000`
- Usuario: `admin`
- Contraseña: `admin`

**Prometheus:** `http://<observability-instance-ip>:9090`

**Loki:** `http://<observability-instance-ip>:3100`

### Entrega 3: AWS con Servicios Gestionados

**Grafana:** `http://<alb-dns-name>/grafana`
- Usuario: `admin`
- Contraseña: `admin`

**Prometheus:** `http://<alb-dns-name>/prometheus`

**CloudWatch:** Consola de AWS CloudWatch
- Métricas: https://console.aws.amazon.com/cloudwatch/
- Logs: https://console.aws.amazon.com/cloudwatch/home?region=us-east-1#logsV2:log-groups

---

## Alertas

### Prometheus (Entregas 1-3)

Alertas configuradas en Prometheus:

**Alta CPU:** Alerta si el uso de CPU supera 80% durante 5 minutos.

**Alta Memoria:** Alerta si el uso de memoria supera 90% durante 5 minutos.

**Cola de RabbitMQ:** Alerta si la longitud de la cola `video_processing` supera 100 mensajes.

**Errores HTTP:** Alerta si la tasa de errores 5xx supera 5% durante 5 minutos.

### CloudWatch Alarms (Entrega 3)

Alarmas configuradas en CloudWatch:

**Alta CPU del ASG:** Alarma si CPUUtilization del ASG supera 80% por 10 minutos.

**Conexiones RDS:** Alarma si DatabaseConnections se acerca al límite de 82.

**Cola de RabbitMQ:** Alarma si la longitud de `video_processing` supera 100 mensajes.

**Fallos del Worker:** Alarma si el DLQ recibe mensajes.

**Almacenamiento RDS:** Alarma si FreeStorageSpace cae por debajo de 2 GB.

---

## Consultas de Logs

### Loki

Consultas de ejemplo en Loki:

**Logs de errores del Core API:**
```
{service="anb_api"} |= "ERROR"
```

**Logs de procesamiento de videos:**
```
{service="worker"} |= "processing video"
```

**Logs de autenticación fallida:**
```
{service="auth_service"} |= "authentication failed"
```

### CloudWatch Logs (Entrega 3)

Consultas de ejemplo en CloudWatch:

**Logs de errores del Core API:**
```
fields @timestamp, @message
| filter @message like /ERROR/
| sort @timestamp desc
| limit 100
```

**Logs de procesamiento de videos:**
```
fields @timestamp, @message
| filter @message like /processing video/
| sort @timestamp desc
| limit 100
```

---

## Integración CloudWatch con Grafana (Entrega 3)

Grafana integra CloudWatch como datasource, permitiendo visualizar métricas de AWS junto con métricas de Prometheus en dashboards unificados.

**Configuración:**
1. Agregar CloudWatch como datasource en Grafana
2. Configurar credenciales AWS (Access Key, Secret Key, región)
3. Crear dashboards que combinen métricas de Prometheus y CloudWatch

**Ejemplo de Dashboard Unificado:**
- CPU del ASG (CloudWatch)
- Longitud de cola de RabbitMQ (Prometheus)
- Latencia de queries de PostgreSQL (CloudWatch)
- Logs agregados (Loki)

---

## Enlaces Relacionados

* [Entrega 1](Entrega-1) - Stack de observabilidad en Docker Compose
* [Entrega 2](Entrega-2) - Stack de observabilidad en AWS EC2
* [Entrega 3](Entrega-3) - Observabilidad con CloudWatch
* [Cómo Iniciar](Cómo-Iniciar) - Guía de instalación

---

**Última actualización:** Noviembre 2025

