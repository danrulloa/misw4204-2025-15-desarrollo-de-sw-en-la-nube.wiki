## [--> LINK AL VIDEO DE PRESENTACIÓN DE ENTREGA 4<--](https://uniandes-my.sharepoint.com/:v:/g/personal/d_ulloa_uniandes_edu_co/IQDYaxet56UnTouRwV-OGnudAXKXD_2zKKLYQrpbnMtgKhs?e=0iEWHN)

https://github.com/user-attachments/assets/e4177e73-5dac-47da-99c3-8427c24265b1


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

# 4. Actualización de Arquitectura

La arquitectura de ANB ha evolucionado para incorporar principios de **alta disponibilidad** y **escalabilidad automática**, garantizando la continuidad del servicio y el procesamiento eficiente de cargas variables. Los cambios principales incluyen: (1) implementación de **Amazon SQS** como broker de mensajería para desacoplar el procesamiento asíncrono de videos, permitiendo que la API REST responda inmediatamente mientras los workers procesan las tareas en segundo plano; (2) configuración de **Auto Scaling Groups** tanto para la capa web (Core API) como para los workers, ajustando automáticamente la capacidad según métricas de CPU y requests, con mínimos de 2 y 1 instancias respectivamente; y (3) distribución de componentes críticos en **dos Availability Zones** (us-east-1a y us-east-1b) para eliminar puntos únicos de fallo.

La configuración Multi-AZ garantiza que si una zona de disponibilidad completa falla, el servicio continúa operando sin interrupción. El **Application Load Balancer** distribuye el tráfico HTTP entre las instancias de Core API en ambas AZs, realizando health checks cada 30 segundos y redirigiendo automáticamente el tráfico ante fallas. Los **workers** consumen mensajes de la cola SQS de forma independiente desde ambas AZs, procesando videos en paralelo y escalando hasta 3 instancias durante picos de carga. Las **bases de datos RDS** (Core y Auth) operan en modo Multi-AZ con réplica sincrónica, garantizando failover automático en menos de 60 segundos. Esta arquitectura proporciona un uptime objetivo del 99.9% y permite realizar mantenimiento sin downtime mediante actualizaciones rolling

---

## 4.1 Diagrama de Componentes

El siguiente diagrama muestra la arquitectura lógica del sistema, destacando la distribución de componentes en múltiples Availability Zones:
> **💡 Nota:** Para una mejor visualización, se recomienda abrir los diagramas en una nueva pestaña haciendo clic derecho sobre la imagen y seleccionando "Abrir imagen en una pestaña nueva" o "Open image in new tab".

<img width="1904" height="650" alt="XLJ1Rjj64BtpAmRkeT715fgWFHHe4LcotG9AB9jkVH5GZ9SJUQlbBZEx56eKkVO3-WSzzf1JRxtgJ_ebdUMAea8AZcnOtDdttimRp_2r3yYXBaqMT304axVdS0epZIl64g4WcBgoSfPi80ylSYhH8dmpoZA_rhP2GO5g4Nbu4Wac5T2k37MGBWQ_Pm2thhR5rB4bXgzUIk3SSK4yTSOnVF5ryubHLEiLH-pkvd8MVx8FMOOg" src="https://github.com/user-attachments/assets/07233949-ac91-46c1-8480-e31a264ed79c" />
**Descripción del flujo:**

1. El **cliente** accede a la aplicación a través del ALB
2. El **ALB** distribuye el tráfico entre las instancias de Core API en ambas AZs
3. Core API valida autenticación con **Auth Service** y consulta/actualiza **RDS Core**
4. Para procesamiento de videos, Core API publica mensaje en **SQS video_tasks**
5. Los **Workers** (distribuidos en ambas AZs) consumen mensajes de SQS, procesan videos y almacenan resultados en **S3**
6. Todos los componentes envían métricas y logs al **Stack de Observabilidad**

## 4.2 Diagrama de Despliegue

El diagrama de despliegue muestra la infraestructura física y la distribución de componentes en la nube de AWS:
> **💡 Nota:** Para una mejor visualización, se recomienda abrir los diagramas en una nueva pestaña haciendo clic derecho sobre la imagen y seleccionando "Abrir imagen en una pestaña nueva" o "Open image in new tab".

<img width="2474" height="1244" alt="dLNDRjj64BxpAGRA8LOHHR3TN0gaY2t9hb4xbaGxlWWeXiinlV5gbzrTod6BFaoFFUG5UlMBTPOhCXBX7wGoB50xt_VD__A3ysXzjLI9bruH77myXBbqKXUGiiL1UcFk13g20Omb5XQN23d1c5of91KLmSx1LTfF4dShTObi1s6MfT6aVUhlMTAIyAWBHHiGRLZZpmJW4CLjOKsbyv5HniAhet7u2nPZSxBhqtVrXq_d4Mer" src="https://github.com/user-attachments/assets/deeb60ca-babf-415e-ae58-618bafb45d4b" />


## 5. Referencias a Documentación de la Evolución del Proyecto

Para mayor detalle sobre la implementación de la infraestructura y su evolución, consultar los siguientes documentos:

### 5.1 Documentación de Infraestructura
- **[infra/README.md](../infra/README.md)**: Guía completa de despliegue con Terraform
  - Requisitos previos y dependencias
  - Variables de configuración
  - Instrucciones paso a paso para `terraform init`, `plan` y `apply`
  - Comandos de verificación post-despliegue
  - Troubleshooting y solución de problemas comunes
  - Estructura de directorios y archivos
  - Gestión de credenciales AWS (perfiles y variables de entorno)

### 5.2 Código de Infraestructura como Código (IaC)
- **[infra/main.tf](../infra/main.tf)**: Definición completa de la infraestructura en Terraform
  - Configuración de providers AWS (versión ~> 5.0)
  - Declaración de todas las variables (`region`, `key_name`, `admin_cidr`, etc.)
  - Data sources para VPC, subnets, AMIs y descubrimiento de instancias ASG
  - Security Groups con reglas de ingress/egress por rol
  - Launch Templates para Core API y Workers con user data scripts
  - Auto Scaling Groups con políticas de target tracking (CPU y requests)
  - RDS PostgreSQL Multi-AZ (Core y Auth) con subnet groups
  - Application Load Balancer con listener rules y target groups
  - S3 bucket con versionado, cifrado y objetos de assets
  - SQS queues (video_tasks y video_dlq) con configuración de visibilidad y retención
  - Outputs con IPs, DNS del ALB, URLs de servicios y configuración de HA

### 5.3 Archivos Complementarios
- **[infra/userdata.sh.tftpl](../infra/userdata.sh.tftpl)**: Template de script de inicialización para instancias EC2
  - Instalación de Docker y Docker Compose
  - Clonado del repositorio y checkout de branch
  - Configuración de variables de entorno por rol
  - Inicio automático de servicios con Docker Compose
  


