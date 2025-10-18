# ANB Rising Stars Showcase - Wiki del Proyecto

Documentación del proyecto **ANB Rising Stars Showcase**, un sistema completo de procesamiento de videos para la Asociación Nacional de Baloncesto (ANB).

---

## Equipo

| Nombre | Correo Institucional |
|--------|---------------------|
| Daniel Ricardo Ulloa Ospina | d.ulloa@uniandes.edu.co |
| David Cruz Vargas | da.cruz84@uniandes.edu.co |
| Frans Taboada | f.taboada@uniandes.edu.co |
| Nicolás Infante | n.infanter@uniandes.edu.co |

**Curso:** MISW4204 - Desarrollo de Software en la Nube  
**Universidad:** Universidad de los Andes  

---

## Sobre el Proyecto

El sistema **ANB Rising Stars Showcase** permite a jugadores aficionados de baloncesto:
- Subir videos cortos demostrando sus habilidades
- Procesamiento automático de videos (recorte, marca de agua, normalización)
- Sistema de votación pública
- Rankings dinámicos de jugadores

### Características Técnicas Destacadas

- **API RESTful** escalable con autenticación JWT  
- **Procesamiento asíncrono** con Celery + RabbitMQ  
- **Arquitectura de microservicios** (API Core, Auth Service, Worker)  
- **Observabilidad completa** (Grafana, Prometheus, Loki, Tempo)  
- **Containerización** con Docker Compose  
- **Pruebas automatizadas** (unitarias + Postman)

---

## Navegación de Entregas

### [Entrega 1 - API REST y Procesamiento Asíncrono](./Entrega-1)

**Fecha de entrega:** [Agregar fecha]  
**Estado:** ✅ Completado

**Contenido:**
- [Arquitectura del Sistema](./Entrega-1#arquitectura)
- [Documentación de API](./Entrega-1#api-documentation)
- [Modelo de Datos](./Entrega-1#modelo-de-datos)
- [Guía de Despliegue](./Entrega-1#deployment-guide)
- [Análisis de Capacidad](./Entrega-1#capacity-planning)
- [Reporte SonarQube](./Entrega-1#sonarqube-report)
- [Video de Sustentación](./Entrega-1#video-sustentacion)

---

### Entrega 2 - Despliegue en la Nube

**Fecha de entrega:** [Por definir]  
**Estado:** 

_(Se actualizará cuando inicie la Entrega 2)_

---

### Entrega 3 - Escalabilidad y Optimización

**Fecha de entrega:** [Por definir]  
**Estado:** 

_(Se actualizará cuando inicie la Entrega 3)_

---

## Inicio Rápido

### Prerrequisitos
- Docker Desktop instalado
- Docker Compose

### Levantar el Sistema

```bash
# Clonar el repositorio
git clone https://github.com/danrulloa/misw4204-2025-15-desarrollo-de-sw-en-la-nube.git
cd misw4204-2025-15-desarrollo-de-sw-en-la-nube

# Levantar todos los servicios
docker compose up -d

# Verificar que todo está corriendo
docker compose ps
```

Servicio | URL | Credenciales
-- | -- | --
Swagger API | http://localhost:8080/api/docs | -
Swagger Auth | http://localhost:8080/auth/docs | -
RabbitMQ Management | http://localhost:15672 | rabbit / rabbitpass
Grafana | http://localhost:8080/grafana/ | admin / admin
Prometheus | http://localhost:9090 | -

---

## 📂 Recursos del Proyecto

### Documentación Técnica

- 📘 [README Principal](https://github.com/danrulloa/misw4204-2025-15-desarrollo-de-sw-en-la-nube#readme) - Guía completa de uso
- 🏗️ [Arquitectura RabbitMQ](https://github.com/danrulloa/misw4204-2025-15-desarrollo-de-sw-en-la-nube/blob/main/rabbitmq/ARQUITECTURA_RABBITMQ.md) - Colas, exchanges y DLX
- 🌱 [Datos de Prueba](https://github.com/danrulloa/misw4204-2025-15-desarrollo-de-sw-en-la-nube/blob/main/core/SEED_DATA.md) - Script de seed data

### Colecciones y Pruebas

- [Colección Postman](https://github.com/danrulloa/misw4204-2025-15-desarrollo-de-sw-en-la-nube/tree/main/collections) - 14 endpoints con tests automatizados
- [Pruebas Unitarias - Core](https://github.com/danrulloa/misw4204-2025-15-desarrollo-de-sw-en-la-nube/tree/main/core/tests)
- [Pruebas Unitarias - Auth](https://github.com/danrulloa/misw4204-2025-15-desarrollo-de-sw-en-la-nube/tree/main/auth_service/tests)

### READMEs de Servicios

- [API Principal (Core)](https://github.com/danrulloa/misw4204-2025-15-desarrollo-de-sw-en-la-nube/blob/main/core/README.md)
- [Servicio de Autenticación](https://github.com/danrulloa/misw4204-2025-15-desarrollo-de-sw-en-la-nube/blob/main/auth_service/README.md)
- [Worker de Procesamiento](https://github.com/danrulloa/misw4204-2025-15-desarrollo-de-sw-en-la-nube/blob/main/worker/README.md)
- [Colecciones Postman](https://github.com/danrulloa/misw4204-2025-15-desarrollo-de-sw-en-la-nube/blob/main/collections/README.md)

---

## 🛠️ Stack Tecnológico

### Backend & APIs
- **Lenguaje:** Python 3.12
- **Framework:** FastAPI
- **Validación:** Pydantic
- **Autenticación:** JWT (JSON Web Tokens)

### Bases de Datos
- **PostgreSQL 15** (2 instancias: auth + core)

### Procesamiento Asíncrono
- **Task Queue:** Celery
- **Message Broker:** RabbitMQ 3.10
- **Procesamiento de Video:** FFmpeg

### Infraestructura
- **Reverse Proxy:** Nginx 1.25
- **Containerización:** Docker + Docker Compose
- **Orquestación:** Docker Compose v2

### Observabilidad
- **Visualización:** Grafana
- **Métricas:** Prometheus
- **Logs:** Loki + Promtail
- **Traces:** Tempo + Jaeger UI
- **Exportadores:** nginx-exporter, pg-exporter, cAdvisor
