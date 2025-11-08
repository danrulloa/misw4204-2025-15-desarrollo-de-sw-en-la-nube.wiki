# ANB Rising Stars Showcase

Sistema de procesamiento de videos para la Asociación Nacional de Baloncesto (ANB). Permite a jugadores aficionados subir videos de sus habilidades, procesarlos automáticamente y permitir que el público vote por sus favoritos.

**Curso:** MISW4204 - Desarrollo de Software en la Nube  
**Universidad:** Universidad de los Andes  
**Año:** 2025

---

## Equipo

| Nombre                      | Correo Institucional                                            |
| --------------------------- | --------------------------------------------------------------- |
| Daniel Ricardo Ulloa Ospina | [d.ulloa@uniandes.edu.co](mailto:d.ulloa@uniandes.edu.co)       |
| David Cruz Vargas           | [da.cruz84@uniandes.edu.co](mailto:da.cruz84@uniandes.edu.co)   |
| Frans Taboada               | [f.taboada@uniandes.edu.co](mailto:f.taboada@uniandes.edu.co)   |
| Nicolás Infante             | [n.infanter@uniandes.edu.co](mailto:n.infanter@uniandes.edu.co) |

---

## Sobre el Proyecto

### Contexto

La Asociación Nacional de Baloncesto (ANB) lanza la iniciativa **ANB Rising Stars Showcase**, un programa orientado a descubrir a los mejores jugadores aficionados de diferentes regiones del país. El objetivo es brindarles la oportunidad de competir en un torneo de exhibición frente a cazatalentos de la liga profesional.

Como parte del proceso de preselección, los jugadores aficionados envían videos cortos demostrando sus habilidades en el baloncesto (entrenamientos, jugadas destacadas, lanzamientos, etc.). La plataforma web desarrollada sirve como centro de carga, almacenamiento y evaluación de estos videos, permitiendo que tanto el público general como un jurado especializado voten por los jugadores más destacados.

### Funcionalidades Principales

**Para Jugadores:**

* Registro en la plataforma con información personal (nombre, ciudad, país)
* Carga de videos de habilidades (duración entre 20-60 segundos, calidad 1080p o superior)
* Seguimiento del estado de procesamiento de sus videos
* Consulta de votos recibidos y posición en rankings

**Procesamiento Automático:**

* Recorte de videos a máximo 30 segundos
* Normalización a resolución 720p con relación de aspecto 16:9
* Eliminación de audio
* Inclusión de cortinillas con el logo de la ANB (intro/outro)
* Aplicación de marca de agua durante el video
* Procesamiento asíncrono para no bloquear la experiencia del usuario

**Para el Público:**

* Visualización de videos procesados de jugadores
* Sistema de votación (un voto por usuario por video)
* Rankings dinámicos mostrando los jugadores más votados por ciudad
* Filtros para explorar jugadores por región

### Evolución del Proyecto

Este proyecto ha evolucionado a lo largo de **3 entregas académicas**, cada una representando una versión diferente del sistema con mejoras en escalabilidad, infraestructura y servicios gestionados:

**Entrega 1:** API REST y procesamiento asíncrono en ambiente local con Docker Compose. Implementación de microservicios, autenticación JWT, procesamiento de videos con Celery y RabbitMQ, y stack de observabilidad completo.

**Entrega 2:** Migración a AWS con 6 instancias EC2 independientes. Despliegue automatizado con Terraform, PostgreSQL distribuido en contenedores, y pruebas de carga en infraestructura de nube.

**Entrega 3:** Escalabilidad automática con Application Load Balancer, Auto Scaling Group para el Core API, Amazon RDS PostgreSQL, Amazon S3 para almacenamiento, y observabilidad mejorada con CloudWatch.

Para detalles específicos de cada entrega, consulta las páginas dedicadas: [Entrega 1](Entrega-1), [Entrega 2](Entrega-2), [Entrega 3](Entrega-3).

---

## Arquitectura del Sistema

El sistema está construido con una arquitectura de microservicios que garantiza escalabilidad, mantenibilidad y separación de responsabilidades. La arquitectura ha evolucionado desde un despliegue local con Docker Compose hasta una solución completa en AWS con servicios gestionados y escalabilidad automática.

Para una descripción detallada de la arquitectura general, consulta [Arquitectura General](Arquitectura-General). Para información específica de cada entrega, revisa las páginas de entregas correspondientes.

### Componentes Principales

**API Principal (Core):** 9 endpoints RESTful documentados con OpenAPI/Swagger. Gestión de videos, endpoints públicos para votación y rankings, autenticación y autorización con JWT.

**Servicio de Autenticación:** Registro y login de usuarios, generación de tokens JWT con refresh tokens, validación de sesiones, base de datos PostgreSQL dedicada.

**Worker de Procesamiento:** Procesamiento asíncrono de videos con Celery, transformación de videos con FFmpeg, actualización automática de estados en base de datos, manejo de reintentos y errores.

**Message Broker:** RabbitMQ con colas durables, Dead Letter Queues (DLQ) para manejo de fallos, reintentos con backoff exponencial, trazabilidad con correlation IDs.

**Observabilidad:** Grafana para dashboards y visualización, Prometheus para métricas de servicios, Loki para agregación de logs, CloudWatch para métricas de AWS (Entrega 3).

**Infraestructura:** Evolución desde Docker Compose local hasta AWS con Application Load Balancer, Auto Scaling Groups, Amazon RDS, Amazon S3 y Terraform para Infrastructure as Code.

---

## Navegación

### Inicio Rápido

* [Cómo Iniciar](Cómo-Iniciar) - Instalación, configuración y troubleshooting
* [Observabilidad](Observabilidad) - Monitoreo, métricas, logs y traces
* [Testing](Testing) - Pruebas unitarias, Postman y Newman CLI

### Arquitectura

* [Arquitectura General](Arquitectura-General) - Descripción general y evolución entre entregas
* [Modelo de Datos](Arquitectura-Modelo-de-Datos) - ERD y entidades
* [Documentación de API](Arquitectura-API-Documentation) - Especificación de endpoints

### Entregas

* [Entrega 1](Entrega-1) - API REST y Procesamiento Asíncrono
* [Entrega 2](Entrega-2) - Despliegue en AWS
* [Entrega 3](Entrega-3) - Escalabilidad en la Capa Web

### Pruebas de Carga

* [Plan de Pruebas](Pruebas-Plan) - Objetivos y escenarios
* [Escenario 1: Capa Web](Pruebas-Escenario-1) - Usuarios concurrentes y throughput
* [Escenario 2: Worker](Pruebas-Escenario-2) - Videos procesados por minuto

---

## Stack Tecnológico

**Backend y APIs:**  
Python 3.12, FastAPI, Pydantic, JWT

**Bases de Datos:**  
PostgreSQL 15 (contenedores o RDS según entrega)

**Procesamiento Asíncrono:**  
Celery, RabbitMQ 3.10, FFmpeg

**Infraestructura:**  
Docker, Docker Compose, Terraform, AWS (EC2, RDS, S3, ALB, ASG), Nginx

**Observabilidad:**  
Grafana, Prometheus, Loki, CloudWatch, Promtail, nginx-exporter, pg-exporter, cAdvisor

---

## Características Técnicas

* **Escalabilidad:** Arquitectura de microservicios con procesamiento asíncrono y escalado automático (Entrega 3)
* **Seguridad:** Autenticación JWT con refresh tokens, validación de permisos
* **Confiabilidad:** Dead Letter Queues, reintentos automáticos, health checks, alta disponibilidad multi-AZ (Entrega 3)
* **Observabilidad:** Métricas, logs y traces distribuidos en tiempo real
* **Calidad:** Pruebas unitarias con cobertura >80%, análisis con SonarQube
* **Portabilidad:** Containerización completa con Docker Compose (Entrega 1) y Infrastructure as Code con Terraform (Entregas 2-3)
* **Documentación:** OpenAPI/Swagger, colecciones Postman, Wiki completa

---

## Enlaces

* [Repositorio GitHub](https://github.com/danrulloa/misw4204-2025-15-desarrollo-de-sw-en-la-nube)
* [Releases](https://github.com/danrulloa/misw4204-2025-15-desarrollo-de-sw-en-la-nube/releases)
* [Colección Postman](https://github.com/danrulloa/misw4204-2025-15-desarrollo-de-sw-en-la-nube/tree/main/collections)
* [README Principal](https://github.com/danrulloa/misw4204-2025-15-desarrollo-de-sw-en-la-nube/blob/main/README.md)

---

**Última actualización:** Noviembre 2025  
**Versión actual:** v3.0.0

