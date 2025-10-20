# ANB Rising Stars Showcase

Sistema de procesamiento de videos para la Asociación Nacional de Baloncesto (ANB). Permite a jugadores aficionados subir videos de sus habilidades, procesarlos automáticamente y permitir que el público vote por sus favoritos.

**Curso:** MISW4204 - Desarrollo de Software en la Nube  
**Universidad:** Universidad de los Andes  

---

## Equipo

| Nombre | Correo Institucional |
|--------|---------------------|
| Daniel Ricardo Ulloa Ospina | d.ulloa@uniandes.edu.co |
| David Cruz Vargas | da.cruz84@uniandes.edu.co |
| Frans Taboada | f.taboada@uniandes.edu.co |
| Nicolás Infante | n.infanter@uniandes.edu.co |

---

## Sobre el Proyecto

### Contexto

La Asociación Nacional de Baloncesto (ANB) lanza la iniciativa **ANB Rising Stars Showcase**, un programa orientado a descubrir a los mejores jugadores aficionados de diferentes regiones del país. El objetivo es brindarles la oportunidad de competir en un torneo de exhibición frente a cazatalentos de la liga profesional.

Como parte del proceso de preselección, los jugadores aficionados envían videos cortos demostrando sus habilidades en el baloncesto (entrenamientos, jugadas destacadas, lanzamientos, etc.). La plataforma web desarrollada sirve como centro de carga, almacenamiento y evaluación de estos videos, permitiendo que tanto el público general como un jurado especializado voten por los jugadores más destacados.

### Funcionalidades Principales

**Para Jugadores:**
- Registro en la plataforma con información personal (nombre, ciudad, país)
- Carga de videos de habilidades (duración entre 20-60 segundos, calidad 1080p o superior)
- Seguimiento del estado de procesamiento de sus videos
- Consulta de votos recibidos y posición en rankings

**Procesamiento Automático:**
- Recorte de videos a máximo 30 segundos
- Normalización a resolución 720p con relación de aspecto 16:9
- Eliminación de audio
- Inclusión de cortinillas con el logo de la ANB (intro/outro)
- Aplicación de marca de agua durante el video
- Procesamiento asíncrono para no bloquear la experiencia del usuario

**Para el Público:**
- Visualización de videos procesados de jugadores
- Sistema de votación (un voto por usuario por video)
- Rankings dinámicos mostrando los jugadores más votados por ciudad
- Filtros para explorar jugadores por región

### Arquitectura del Sistema

El sistema está construido con una arquitectura de microservicios que garantiza escalabilidad, mantenibilidad y separación de responsabilidades:

**API Principal (Core):**
- 9 endpoints RESTful documentados con OpenAPI/Swagger
- Gestión de videos (upload, consulta, eliminación)
- Endpoints públicos para votación y rankings
- Autenticación y autorización con JWT

**Servicio de Autenticación:**
- Registro y login de usuarios
- Generación de tokens JWT con refresh tokens
- Validación de sesiones
- Base de datos PostgreSQL dedicada

**Worker de Procesamiento:**
- Procesamiento asíncrono de videos con Celery
- Transformación de videos con FFmpeg
- Actualización automática de estados en base de datos
- Manejo de reintentos y errores

**Message Broker:**
- RabbitMQ con colas durables
- Dead Letter Queues (DLQ) para manejo de fallos
- Reintentos con backoff exponencial
- Trazabilidad con correlation IDs

**Observabilidad:**
- Grafana para dashboards y visualización
- Prometheus para métricas de servicios
- Loki para agregación de logs
- Tempo para distributed tracing
- Exportadores para Nginx, PostgreSQL y contenedores

**Infraestructura:**
- Nginx como reverse proxy
- Docker Compose para orquestación
- Dos instancias de PostgreSQL (auth y core)
- Volúmenes persistentes para datos
- Redes aisladas para seguridad

### Flujo de Trabajo

1. **Registro y Autenticación:** El jugador se registra y obtiene un token JWT
2. **Carga de Video:** Sube su video a través del endpoint de upload
3. **Encolado:** La API guarda el archivo y encola una tarea en RabbitMQ
4. **Procesamiento:** El worker procesa el video (recorte, normalización, marca de agua)
5. **Actualización:** El estado del video cambia a "processed" en la base de datos
6. **Votación:** El público puede votar por los videos procesados
7. **Rankings:** Los jugadores más votados aparecen en los rankings por ciudad

---

## Navegación

### Inicio Rápido
- [Cómo Iniciar](Cómo-Iniciar) - Instalación, configuración y troubleshooting
- [Observabilidad](Observabilidad) - Monitoreo, métricas, logs y traces
- [Testing](Testing) - Pruebas unitarias, Postman y Newman CLI

### Arquitectura
- [Descripción General](Arquitectura-Descripción) - Decisiones de diseño y patrones
- [Modelo de Datos](Arquitectura-Modelo-de-Datos) - ERD y entidades
- [Modelo de Despliegue](Arquitectura-Modelo-de-Despliegue) - Contenedores y redes
- [Diagrama de Componentes](Arquitectura-Diagrama-de-Componentes) - Microservicios e interacciones
- [Flujo de Proceso](Arquitectura-Flujo-de-Proceso) - Procesamiento de videos end-to-end
- [API Documentation](Arquitectura-API-Documentation) - Especificación de endpoints
- [Reporte SonarQube](Arquitectura-SonarQube-Report) - Análisis de calidad de código

### Pruebas de Carga
- [Plan de Pruebas](Pruebas-Plan) - Objetivos y escenarios
- [Escenario 1: Capa Web](https://github.com/danrulloa/misw4204-2025-15-desarrollo-de-sw-en-la-nube/wiki/Pruebas-Plan#an%C3%A1lisis-de-resultados) - Usuarios concurrentes y throughput

### Entregas
- [Entrega 1](Entrega-1) - API REST y Procesamiento Asíncrono

---

## Stack Tecnológico

**Backend y APIs:**  
Python 3.12, FastAPI, Pydantic, JWT

**Bases de Datos:**  
PostgreSQL 15 (2 instancias: auth y core)

**Procesamiento Asíncrono:**  
Celery, RabbitMQ 3.10, FFmpeg

**Infraestructura:**  
Docker, Docker Compose, Nginx 1.25

**Observabilidad:**  
Grafana, Prometheus, Loki, Tempo, Promtail, nginx-exporter, pg-exporter, cAdvisor

---

## Características Técnicas

- **Escalabilidad:** Arquitectura de microservicios con procesamiento asíncrono
- **Seguridad:** Autenticación JWT con refresh tokens, validación de permisos
- **Confiabilidad:** Dead Letter Queues, reintentos automáticos, health checks
- **Observabilidad:** Métricas, logs y traces distribuidos en tiempo real
- **Calidad:** Pruebas unitarias con cobertura >80%, análisis con SonarQube
- **Portabilidad:** Containerización completa con Docker Compose
- **Documentación:** OpenAPI/Swagger, colecciones Postman, Wiki completa

---

## Enlaces

- [Repositorio GitHub](https://github.com/danrulloa/misw4204-2025-15-desarrollo-de-sw-en-la-nube)
- [Releases](https://github.com/danrulloa/misw4204-2025-15-desarrollo-de-sw-en-la-nube/releases)
- [Colección Postman](https://github.com/danrulloa/misw4204-2025-15-desarrollo-de-sw-en-la-nube/tree/main/collections)
- [README Principal](https://github.com/danrulloa/misw4204-2025-15-desarrollo-de-sw-en-la-nube#readme)

---

**Última actualización:** Enero 2025  
**Versión actual:** v1.0.0