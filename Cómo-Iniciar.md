# Cómo Iniciar

Esta guía describe cómo iniciar el proyecto ANB Rising Stars Showcase en diferentes entornos según la entrega que desees ejecutar.

---

## Entrega 1: Docker Compose Local

### Prerrequisitos

- Docker Desktop (o Docker Engine + Docker Compose)
- 8 GB RAM mínimo
- 50 GB disco disponible

### Instalación

1. Clonar el repositorio:
```bash
git clone https://github.com/danrulloa/misw4204-2025-15-desarrollo-de-sw-en-la-nube.git
cd misw4204-2025-15-desarrollo-de-sw-en-la-nube
```

2. Levantar todos los servicios:
```bash
docker compose up -d
```

3. Verificar estado:
```bash
docker compose ps
```

4. Cargar datos de prueba (opcional):
```bash
docker compose exec anb_api python seed_data.py
```

### Acceso a Servicios

| Servicio | URL | Credenciales |
|----------|-----|--------------|
| Swagger API Principal | http://localhost:8080/api/docs | - |
| Swagger Autenticación | http://localhost:8080/auth/docs | - |
| RabbitMQ Management | http://localhost:15672 | rabbit / rabbitpass |
| Grafana | http://localhost:8080/grafana/ | admin / admin |

### Comandos Útiles

```bash
# Ver logs
docker compose logs -f anb_api
docker compose logs -f worker

# Detener servicios
docker compose down

# Reconstruir servicios
docker compose up -d --build --force-recreate
```

---

## Entrega 2: AWS EC2

### Prerrequisitos

- Cuenta AWS configurada
- AWS CLI instalado y configurado
- Terraform instalado
- Docker Desktop (o Docker Engine) para desarrollo local
- Credenciales de AWS Academy (si aplica)

### Instalación

1. Clonar el repositorio:
```bash
git clone https://github.com/danrulloa/misw4204-2025-15-desarrollo-de-sw-en-la-nube.git
cd misw4204-2025-15-desarrollo-de-sw-en-la-nube/infra
```

2. Inicializar Terraform:
```bash
terraform init
```

3. Planificar y aplicar infraestructura:
```bash
terraform apply -var="repo_branch=v2.0.0"
# Confirmar con 'yes'
```

4. Obtener DNS del Web Server (Nginx):
```bash
terraform output web_server_dns
```

5. Cargar datos de prueba (opcional, requiere SSH a la instancia Core):
```bash
ssh -i your-key.pem ubuntu@<core-instance-ip>
docker compose exec anb_api python seed_data.py
```

### Acceso a Servicios

| Servicio | URL | Credenciales |
|----------|-----|--------------|
| Swagger API Principal | `http://<web-server-dns>/api/docs` | - |
| Swagger Autenticación | `http://<web-server-dns>/auth/docs` | - |
| RabbitMQ Management | `http://<rabbitmq-instance-ip>:15672` | rabbit / rabbitpass |
| Grafana | `http://<observability-instance-ip>:3000` | admin / admin |

> **Nota:** Las IPs públicas de las instancias EC2 cambian cada vez que se levanta el sandbox de AWS Academy. Consultar las IPs actuales en la consola de AWS EC2 después del despliegue.

### Comandos Útiles

```bash
# Ver outputs de Terraform
terraform output

# Destruir infraestructura
terraform destroy

# Ver estado de instancias EC2
aws ec2 describe-instances --filters "Name=tag:Name,Values=anb-*"
```

---

## Entrega 3: AWS con Servicios Gestionados

### Prerrequisitos

- Cuenta AWS configurada
- AWS CLI instalado y configurado
- Terraform instalado
- Docker Desktop (o Docker Engine) para desarrollo local
- Credenciales de AWS Academy (temporales, requieren renovación)

### Instalación

1. Clonar el repositorio:
```bash
git clone https://github.com/danrulloa/misw4204-2025-15-desarrollo-de-sw-en-la-nube.git
cd misw4204-2025-15-desarrollo-de-sw-en-la-nube/infra
```

2. Configurar credenciales AWS Academy:
```bash
# Exportar credenciales temporales
export AWS_ACCESS_KEY_ID="ASIA..."
export AWS_SECRET_ACCESS_KEY="..."
export AWS_SESSION_TOKEN="..."
export AWS_REGION="us-east-1"
```

3. Crear archivo `terraform.tfvars`:
```hcl
rds_password = "tu_password_segura_aqui"
```

4. Inicializar Terraform:
```bash
terraform init
```

5. Planificar y aplicar infraestructura:
```bash
terraform apply -var="repo_branch=develop"
# Confirmar con 'yes'
```

6. Obtener DNS del ALB:
```bash
terraform output alb_dns_name
```

7. Cargar datos de prueba (opcional, requiere SSH a una instancia Core del ASG):
```bash
# Obtener IP de una instancia del ASG
aws ec2 describe-instances --filters "Name=tag:Name,Values=anb-core-*" --query "Reservations[].Instances[?State.Name=='running'].PublicIpAddress" --output text

# Conectarse por SSH
ssh -i your-key.pem ubuntu@<core-instance-ip>
docker compose exec anb_api python seed_data.py
```

### Acceso a Servicios

| Servicio | URL | Credenciales |
|----------|-----|--------------|
| Swagger API Principal | `http://<alb-dns-name>/api/docs` | - |
| Swagger Autenticación | `http://<alb-dns-name>/auth/docs` | - |
| RabbitMQ Management | `http://<alb-dns-name>/rabbitmq` | rabbit / rabbitpass |
| Grafana | `http://<alb-dns-name>/grafana` | admin / admin |

### Comandos Útiles

```bash
# Ver outputs de Terraform
terraform output

# Ver estado del ASG
aws autoscaling describe-auto-scaling-groups --auto-scaling-group-names anb-core-asg

# Ver instancias del ASG
aws ec2 describe-instances --filters "Name=tag:aws:autoscaling:groupName,Values=anb-core-asg"

# Ver métricas de CloudWatch
aws cloudwatch get-metric-statistics --namespace AWS/EC2 --metric-name CPUUtilization --dimensions Name=AutoScalingGroupName,Value=anb-core-asg --start-time 2025-11-08T00:00:00Z --end-time 2025-11-08T23:59:59Z --period 3600 --statistics Average

# Destruir infraestructura
terraform destroy
```

---
## Enlaces Relacionados

* [Entrega 1](Entrega-1) - Detalles de la implementación local
* [Entrega 2](Entrega-2) - Detalles del despliegue en AWS EC2
* [Entrega 3](Entrega-3) - Detalles de la escalabilidad automática
* [Observabilidad](Observabilidad) - Stack de monitoreo
* [Testing](Testing) - Pruebas unitarias y Postman

---

**Última actualización:** Noviembre 2025

