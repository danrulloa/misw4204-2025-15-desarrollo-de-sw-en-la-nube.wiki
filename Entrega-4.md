# Cambios Arquitectónicos: Semana 5 → Semana 6

Este documento resume los cambios y mejoras de arquitectura entre las versiones **semana 5** y **semana 6** de la infraestructura ANB.

## 1. Estado anterior (semana 5)

- **Core/API**: desplegado en **Auto Scaling Group** detrás de un **Application Load Balancer (ALB)** → alta disponibilidad básica del servicio core.
- **Worker de video**: una **instancia única EC2** sin autoescalado.
- **Broker de mensajes**: **RabbitMQ** en una EC2 dedicada (SPOF).
- **Datos**: RDS para core y auth; S3 para almacenamiento de videos.
- **Observabilidad**: instancia EC2 dedicada.

## 2. Cambios principales (semana 6)

### 2.1 Orquestación asíncrona

- RabbitMQ es reemplazado por **Amazon SQS**:
  - Cola principal: `video_tasks`
  - **Dead Letter Queue (DLQ)**: `video_dlq` para mensajes que fallan repetidamente
- La API ahora encola tareas directamente en SQS, reduciendo puntos de falla y operaciones manuales.

### 2.2 Workers escalables

- El worker pasa a ser un **Auto Scaling Group**, reemplazando la instancia única EC2.
- Configuración mediante `worker_lt` + `aws_autoscaling_group.worker`.
- Escalamiento automático basado en métricas (CPU u otras).
- Múltiples workers consumen desde `video_tasks`.

### 2.3 Alta disponibilidad del Core

- Se refuerza el patrón existente:
  - **ALB público** distribuyendo tráfico.
  - **ASG del core** operando en múltiples AZ.
  - **RDS multi-AZ** (según configuración del curso).
- Aumenta la tolerancia a fallos de instancias o zonas completas.

## 3. Impacto global

- **Alta disponibilidad reforzada** gracias al ALB + ASG + RDS multi-AZ + SQS sin SPOF.
- **Mayor escalabilidad** al convertir el worker en un ASG.
- **Simplificación operativa** al eliminar RabbitMQ autogestionado.
- **Mejor resiliencia** mediante DLQ para trazabilidad y recuperación de errores.

