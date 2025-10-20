La primera entrega del proyecto comprende la implementación de una **API REST escalable con orquestación de tareas asíncronas** para el procesamiento de archivos de video. Esta entrega establece los fundamentos de la arquitectura de microservicios que se utilizará en las siguientes fases del proyecto.
---
### [--> LINK AL VIDEO DE PRESENTACIÓN DE ENTREGA 1<--](https://uniandes-my.sharepoint.com/:v:/g/personal/d_ulloa_uniandes_edu_co/ETRwmvtwl1tOt-pavZMysVABmnp1PJcrCODj6w8N9bc8OA?e=vwvuGg)
---
## PRuebas de Carga - Escenario 1: Capacidad de la Capa Web

**Objetivo:** Determinar el número de usuarios concurrentes que la API soporta manteniendo SLOs.

**[VER RESULTADOS COMPLETOS →](https://github.com/danrulloa/misw4204-2025-15-desarrollo-de-sw-en-la-nube/wiki/Pruebas-Plan#an%C3%A1lisis-de-resultados)**

## Resumen de Resultados

### Prueba 1: Sanidad (Smoke Test)
- **Configuración:** 5 VUs durante 1 minuto
- ✅ **Resultado:** p95 = 786 ms (< 1s)
- ✅ **Tasa de éxito:** 100%
- ✅ **Sin errores 4xx/5xx**

**Análisis:**
- La prueba de sanidad confirma que el flujo de subida funciona correctamente en condiciones de baja concurrencia
- El p95 de 786 ms está por debajo del SLO más estricto (1s), por lo que se considera aceptable
- No se observan errores 4xx/5xx ni timeouts

**Conclusión:**
- Sanidad claramente cumple con el objetivo; el sistema está operativo y las métricas se recogen correctamente

---

### Prueba 2: Escalamiento Rápido (Ramp-up)
- **Configuración:** Ramp-up hasta 100 VUs
- ⚠️ **Resultado:** p95 > 1s con más de 5 VUs concurrentes
- **Observación:** Degradación de latencia en entorno local con recursos limitados
- **Cuello de botella identificado:** I/O de disco y buffering de Nginx

**Análisis:**
- En este entorno (máquina local con Docker Desktop y recursos limitados) la API comienza a degradarse cuando se incrementan los VUs más allá de ~5 concurrentes
- Aunque el throughput sube, el p95 crece y supera el umbral estricto de 1s, indicando que la API no mantiene el SLO bajo esa carga
- Probablemente los factores limitantes son I/O de disco (escritura temporal de uploads) o configuración de Nginx/proxy buffering

**Conclusión:**
- Solo soportamos 5 VUs sin degradación significativa en latencia en este entorno. Por encima de ese nivel la latencia p95 ya supera 1s

**Recomendaciones:**
- Investigar y optimizar:
  - Nginx: streaming y proxy buffering para evitar grandes buffers en memoria
  - Aumentar recursos (CPU/RAM) o ejecutar la prueba en infraestructura con más capacidad para evaluar un techo real

---

### Prueba 3: Sostenida Corta
- **Configuración:** 5 minutos al 80% del nivel aceptable (ajustado a 5 VUs por la degradación observada)
- ✅ **Sin errores 5xx** (disponibilidad mantenida)
- ⚠️ **Latencia p95 degradada** vs sanidad
- **Conclusión:** El sistema mantiene disponibilidad funcional bajo carga

**Análisis:**
- La prueba sostenida confirma que, aunque la latencia p95 está degradada comparada con sanidad, el servicio no entra en fallo ni retorna errores 5xx
- Esto indica que el sistema sufre en latencia pero mantiene disponibilidad funcional

**Conclusión:**
- Igual que en Escalamiento, hay degradación en latencia pero sin errores. El sistema puede sostener la carga a costa de mayor latencia

**Recomendaciones:**
- Si el SLO es p95 ≤ 1s, entonces este entorno no cumple; si el SLO tolera p95 ≤ 5s, la carga es aceptable
- Priorizar mitigaciones: optimización de uploads streaming, tuning de proxy, evaluar subida directa a almacenamiento si procede

---

## Conclusiones Generales

### Capacidad del Sistema en Entorno Local
- **Soporta 5 VUs concurrentes** sin degradación (p95 < 1s)
- **Mantiene disponibilidad** bajo carga mayor (sin errores 5xx)
- **Degradación de latencia** identificada por limitaciones de entorno (Docker Desktop local)

### Cuellos de Botella Identificados
1. **I/O de disco** durante uploads
2. **Buffering de Nginx** con archivos grandes
3. **Recursos limitados** del entorno local

### Recomendaciones
- **Optimizar streaming de uploads** en Nginx
- **Evaluar uploads directos** a almacenamiento externo (S3)
- **Ejecutar pruebas en entorno cloud** con más recursos

---

## Evidencias Gráficas

### Prueba de Sanidad
![Sanidad Test](https://github.com/user-attachments/assets/eefef2e4-c6d0-4429-ad5d-183f67301bd4)

### Prueba de Escalamiento
![Escalamiento Test](https://github.com/user-attachments/assets/71ecefe3-2257-44d5-8117-14b3afec33f0)

### Prueba Sostenida
![Sostenida Test](https://github.com/user-attachments/assets/5e00ee5d-6436-4d54-97d4-371a0b11a4ed)

---

## Métricas Detalladas

### Configuración de Pruebas
- **Herramienta:** k6 (Grafana k6)
- **Entorno:** Windows 11, Docker Desktop 4.x
- **Recursos:** 8 cores CPU, 8 GB RAM, 50 GB disco
- **Archivo de prueba:** testVideo.mp4 (~10 MB)

### Criterios de Éxito/Fallo

**Capacidad Máxima** - Mayor número de usuarios concurrentes que cumple:
- ✅ **p95 de endpoints ≤ 1s** (criterio ideal)
- ⚠️ **p95 de endpoints ≤ 5s** (criterio ajustado considerando procesamiento real)
- ✅ **Errores (4xx evitables/5xx) ≤ 5%**
- ✅ **Sin resets/timeouts anómalos ni throttling del almacenamiento**

### Resultados por Prueba

| Prueba | VUs | Duración | p95 | p99 | Errores | Estado |
|--------|-----|----------|-----|-----|---------|--------|
| Sanidad | 5 | 1 min | 786ms | <1s | 0% | ✅ |
| Escalamiento | 100 | 8 min | >1s | >2s | <5% | ⚠️ |
| Sostenida | 5 | 5 min | >1s | >2s | 0% | ⚠️ |

---

## Análisis de Degradación

### Factores Limitantes Identificados

1. **I/O de Disco**
   - Escritura temporal de uploads grandes
   - Saturación de disco durante múltiples uploads concurrentes
   - Recomendación: Implementar streaming de uploads

2. **Nginx Buffering**
   - Buffers grandes en memoria para archivos de video
   - Configuración no optimizada para uploads grandes
   - Recomendación: Ajustar `client_max_body_size` y buffering

3. **Recursos del Entorno**
   - Docker Desktop con recursos limitados
   - Competencia por recursos entre contenedores
   - Recomendación: Ejecutar en entorno cloud con más recursos

### Estrategias de Optimización

**Corto Plazo:**
- Optimizar configuración de Nginx para uploads
- Ajustar timeouts y buffers
- Implementar streaming de archivos

**Mediano Plazo:**
- Migrar a almacenamiento externo (S3)
- Implementar uploads directos con pre-signed URLs
- Optimizar procesamiento asíncrono

**Largo Plazo:**
- Ejecutar pruebas en entorno cloud
- Implementar auto-scaling
- Optimizar arquitectura para mayor throughput

---

## Próximos Pasos

1. **Optimización Inmediata:**
   - Revisar configuración de Nginx
   - Implementar streaming de uploads
   - Ajustar timeouts y buffers

2. **Pruebas en Cloud:**
   - Ejecutar mismas pruebas en AWS/GCP
   - Comparar resultados con entorno local
   - Identificar techo real del sistema

3. **Monitoreo Continuo:**
   - Implementar alertas de latencia
   - Métricas de throughput en tiempo real
   - Dashboard de capacidad del sistema

---

---
### Objetivos Cumplidos

✅ Diseñar e implementar una API RESTful escalable y segura para la gestión de usuarios y recursos

✅ Implementar un sistema de procesamiento asíncrono con colas de mensajes, mecanismos de reintento y manejo de fallos

✅ Administrar el almacenamiento de archivos garantizando seguridad, eficiencia y disponibilidad

✅ Orquestar el despliegue de la aplicación en un entorno basado en contenedores

✅ Documentar la arquitectura del sistema, decisiones de diseño y contratos de la API

---

## Componentes Implementados

### Servicios de Aplicación

**API Principal (Core)**
- 9 endpoints RESTful documentados con OpenAPI/Swagger
- Gestión de videos (upload, consulta, eliminación)
- Sistema de votación pública
- Rankings dinámicos por ciudad
- Autenticación con JWT

**Servicio de Autenticación**
- Registro y login de usuarios
- Generación de tokens JWT con refresh tokens
- Validación de sesiones
- Base de datos PostgreSQL dedicada

**Worker de Procesamiento**
- Procesamiento asíncrono con Celery y FFmpeg
- Transformaciones de video:
  - Recorte a máximo 30 segundos
  - Normalización a 720p (16:9)
  - Eliminación de audio
  - Marca de agua de ANB
  - Cortinillas de intro/outro
- Actualización automática de estados

### Infraestructura

**Message Broker (RabbitMQ)**
- Colas durables con persistencia
- Dead Letter Queues (DLQ) para manejo de fallos
- Reintentos con backoff exponencial
- Trazabilidad con correlation IDs

**Bases de Datos (PostgreSQL)**
- 2 instancias separadas (auth y core)
- Modelo de datos normalizado
- Índices optimizados para queries frecuentes

**Reverse Proxy (Nginx)**
- Único punto de entrada (puerto 8080)
- Configuración para uploads grandes (100MB)
- Timeouts extendidos para procesamiento
- Balanceo de carga preparado

**Stack de Observabilidad**
- Grafana para dashboards y visualización
- Prometheus para métricas de servicios
- Loki para agregación de logs
- Promtail para recolección de logs
- Exportadores: nginx-exporter, pg-exporter, cAdvisor

---

## Checklist de Evaluación

### 1. Diseño e Implementación de la API RESTful (40%)

✅ **Implementación de endpoints** - 9 endpoints conforme a especificación
- `/auth/api/v1/signup` - Registro de usuarios
- `/auth/api/v1/login` - Inicio de sesión
- `/auth/api/v1/refresh` - Refresh token
- `/api/videos/upload` - Subir video
- `/api/videos` - Listar mis videos
- `/api/videos/{id}` - Consultar video específico
- `/api/videos/{id}` - Eliminar video
- `/api/public/videos` - Listar videos públicos
- `/api/public/videos/{id}/vote` - Votar por video
- `/api/public/rankings` - Ver rankings

✅ **Gestión de solicitudes y respuestas** - Códigos HTTP apropiados
- 200 OK, 201 Created, 400 Bad Request, 401 Unauthorized, 403 Forbidden, 404 Not Found, 500 Internal Server Error

✅ **Validación y manejo de errores** - Pydantic schemas con validación rigurosa
- Validación de tipos de datos
- Mensajes de error consistentes y descriptivos
- Exception handlers globales

### 2. Autenticación y Seguridad (5%)

✅ **Implementación de JWT** - Tokens para autenticación y autorización
- Access tokens con expiración corta (1 hora)
- Refresh tokens con expiración larga (7 días)
- Claims con información del usuario (user_id, email, first_name, last_name, city)

✅ **Protección de endpoints** - Verificación de permisos
- Middleware de autenticación en endpoints protegidos
- Validación de ownership (usuario solo accede a sus recursos)
- Sesiones persistidas en base de datos

### 3. Procesamiento Asíncrono de Tareas (20%)

✅ **Configuración del sistema de gestión de tareas** - Celery con RabbitMQ
- Broker: RabbitMQ con colas durables
- Backend de resultados: rpc://
- Worker configurable (escalable horizontalmente)

✅ **Implementación y monitoreo de tareas** - Ejecución eficiente y trazable
- Tarea de procesamiento de video con FFmpeg
- Estados: uploaded → processing → processed/failed
- Logs estructurados con correlation IDs

✅ **Manejo de errores y reintentos** - Estrategias para fallos
- Dead Letter Queue (video_dlq)
- Cola de reintentos con TTL (video_retry_60s)
- Backoff exponencial
- Max reintentos: 3

### 4. Gestión y Almacenamiento de Archivos (5%)

✅ **Almacenamiento seguro** - Gestión eficiente y confiable
- Filesystem local en `./core/storage`
- Estructura organizada: `uploads/` y `processed/`
- Validación de tipos MIME y tamaños

✅ **Conversión y procesamiento** - Transformación de archivos
- FFmpeg para procesamiento de video
- Configuración optimizada (preset, resolución, codec)
- Aplicación de marca de agua y cortinillas

✅ **Acceso y descarga** - Mecanismos seguros
- URLs relativas en base de datos
- Validación de ownership antes de servir archivos
- Rutas protegidas por autenticación

✅ **Capa de abstracción** - Patrón de diseño recomendado
- Preparado para migración futura a S3/MinIO
- Interfaces desacopladas de implementación

### 5. Despliegue y Entorno de Ejecución (10%)

✅ **Uso de Docker y Docker Compose** - Configuración apropiada
- 15 contenedores orquestados
- Health checks en servicios críticos
- Restart policies configuradas
- Volúmenes persistentes para datos

✅ **Configuración de Nginx** - Servidor proxy inverso
- Reverse proxy con upstreams configurados
- Client max body size: 100MB
- Timeouts extendidos: 600s
- Security: filesystem read-only, no-new-privileges

### 6. Documentación (10%)

✅ **Modelo de datos** - ERD y descripción de entidades
- [Modelo de Datos](Arquitectura-Modelo-de-Datos)
- Diagrama ERD con relaciones
- 2 bases de datos: auth (users, sessions) y core (videos, votes)

✅ **Documentación de la API** - OpenAPI/Swagger y Postman
- [API Documentation](Arquitectura-API-Documentation)
- Swagger UI en `/api/docs` y `/auth/docs`
- Colección Postman con 14 endpoints y tests automatizados
- Environment variables configuradas

✅ **Diagrama de componentes** - Arquitectura del sistema
- [Diagrama de Componentes](Arquitectura-Diagrama-de-Componentes)
- Microservicios e interacciones
- Capas: Gateway, APIs, Mensajería, Worker, Almacenamiento, Observabilidad

✅ **Diagrama de flujo de procesos** - Procesamiento de videos
- [Flujo de Proceso](Arquitectura-Flujo-de-Proceso)
- Carga → Encolado → Procesamiento → Actualización → Disponibilidad

✅ **Despliegue y documentación** - Infraestructura y guía
- [Modelo de Despliegue](Arquitectura-Modelo-de-Despliegue)
- 15 contenedores, 2 redes, 5 volúmenes
- [Cómo Iniciar](Cómo-Iniciar) - Guía paso a paso reproducible

✅ **Reporte de análisis de SonarQube** - Calidad de código
- [Reporte SonarQube](Arquitectura-SonarQube-Report)
- Métricas de bugs, vulnerabilidades, code smells
- Cobertura de pruebas unitarias (>80%)
- Quality gate: PASSED

### 7. Pruebas de Carga (10%)

✅ **Plan de pruebas de capacidad** - Análisis detallado
- [Plan de Pruebas](Pruebas-Plan)
- Escenario 1: Capacidad de Capa Web (usuarios concurrentes)
- Escenario 2: Rendimiento de Worker (videos/min)
- Herramientas: k6, Prometheus, Grafana

✅ **Ejecución y resultados** - Métricas y análisis
- Los resultados estan en el mismo [Plan de Pruebas](Pruebas-Plan)
- Propuestas de mejora y escalabilidad

---

## Video Procesado por la plataforma

[Presentación Entrega 1 - Grupo 6](https://uniandes-my.sharepoint.com/:u:/g/personal/d_ulloa_uniandes_edu_co/EU1bOzFkardBo8GJ8toN0d0BlPrX4QIPdpUKGDAPgxF9pQ?e=rU1qhi)

---

## Documentación Completa

Toda la documentación del proyecto está organizada en la **Wiki de GitHub**:

### Inicio y Configuración

- **[Home](Home)** - Página principal con información del proyecto
- **[Cómo Iniciar](Cómo-Iniciar)** - Instalación, configuración y troubleshooting
- **[Observabilidad](Observabilidad)** - Stack de monitoreo (Grafana, Prometheus, Loki)
- **[Testing](Testing)** - Pruebas unitarias, Postman y Newman CLI

### Arquitectura del Sistema

- **[Descripción General](Arquitectura-Descripción)** - Decisiones de diseño y patrones
- **[Modelo de Datos](Arquitectura-Modelo-de-Datos)** - ERD y descripción de entidades
- **[Modelo de Despliegue](Arquitectura-Modelo-de-Despliegue)** - Contenedores, redes y volúmenes
- **[Diagrama de Componentes](Arquitectura-Diagrama-de-Componentes)** - Microservicios e interacciones
- **[Flujo de Proceso](Arquitectura-Flujo-de-Proceso)** - Procesamiento end-to-end de videos
- **[API Documentation](Arquitectura-API-Documentation)** - Especificación completa de endpoints
- **[Reporte SonarQube](Arquitectura-SonarQube-Report)** - Análisis de calidad de código

### Pruebas de Carga

- **[Plan de Pruebas](Pruebas-Plan)** - Objetivos, escenarios, herramientas y procedimientos
- **[Escenario 1: Capa Web](Pruebas-Escenario-1)** - Usuarios concurrentes, latencia y throughput
- **[Escenario 2: Worker](Pruebas-Escenario-2)** - Capacidad de procesamiento de videos

---

## Recursos en el Repositorio

### Código Fuente

**API Principal:**
- [`/core`](https://github.com/danrulloa/misw4204-2025-15-desarrollo-de-sw-en-la-nube/tree/main/core) - FastAPI con tests unitarios (95 tests)
- [`/core/README.md`](https://github.com/danrulloa/misw4204-2025-15-desarrollo-de-sw-en-la-nube/blob/main/core/README.md) - Guía de desarrollo local

**Servicio de Autenticación:**
- [`/auth_service`](https://github.com/danrulloa/misw4204-2025-15-desarrollo-de-sw-en-la-nube/tree/main/auth_service) - FastAPI con tests unitarios
- [`/auth_service/README.md`](https://github.com/danrulloa/misw4204-2025-15-desarrollo-de-sw-en-la-nube/blob/main/auth_service/README.md) - Guía de desarrollo local

**Worker:**
- [`/worker`](https://github.com/danrulloa/misw4204-2025-15-desarrollo-de-sw-en-la-nube/tree/main/worker) - Celery worker con FFmpeg
- [`/worker/README.md`](https://github.com/danrulloa/misw4204-2025-15-desarrollo-de-sw-en-la-nube/blob/main/worker/README.md) - Guía de desarrollo local

### Colecciones Postman

**Ubicación:** [`/collections`](https://github.com/danrulloa/misw4204-2025-15-desarrollo-de-sw-en-la-nube/tree/main/collections)

- `ANB_Basketball_API.postman_collection.json` - 14 endpoints con tests automatizados
- `ANB_Basketball_API.postman_environment.json` - Variables de entorno
- [`README.md`](https://github.com/danrulloa/misw4204-2025-15-desarrollo-de-sw-en-la-nube/blob/main/collections/README.md) - Guía de uso

### Configuración de Infraestructura

**Orquestación:**
- [`compose.yaml`](https://github.com/danrulloa/misw4204-2025-15-desarrollo-de-sw-en-la-nube/blob/main/compose.yaml) - Docker Compose con 15 servicios

**Nginx:**
- [`/nginx/nginx.conf`](https://github.com/danrulloa/misw4204-2025-15-desarrollo-de-sw-en-la-nube/blob/main/nginx/nginx.conf) - Configuración del reverse proxy

**RabbitMQ:**
- [`/rabbitmq/definitions.json`](https://github.com/danrulloa/misw4204-2025-15-desarrollo-de-sw-en-la-nube/blob/main/rabbitmq/definitions.json) - Topología de colas
- [`/rabbitmq/ARQUITECTURA_RABBITMQ.md`](https://github.com/danrulloa/misw4204-2025-15-desarrollo-de-sw-en-la-nube/blob/main/rabbitmq/ARQUITECTURA_RABBITMQ.md) - Documentación técnica

**Observabilidad:**
- [`/observability`](https://github.com/danrulloa/misw4204-2025-15-desarrollo-de-sw-en-la-nube/tree/main/observability) - Configuración de Grafana, Prometheus, Loki, Promtail

### Plan de Pruebas de Carga

**Ubicación:** [`/capacity-planning`](https://github.com/danrulloa/misw4204-2025-15-desarrollo-de-sw-en-la-nube/tree/main/capacity-planning)

- [`plan_de_pruebas.md`](https://github.com/danrulloa/misw4204-2025-15-desarrollo-de-sw-en-la-nube/blob/main/capacity-planning/plan_de_pruebas.md) - Plan de análisis de capacidad

**Scripts k6:**
- [`/K6/1sanidad.js`](https://github.com/danrulloa/misw4204-2025-15-desarrollo-de-sw-en-la-nube/blob/main/K6/1sanidad.js) - Smoke test (5 VUs, 1 min)
- [`/K6/2escalamiento.js`](https://github.com/danrulloa/misw4204-2025-15-desarrollo-de-sw-en-la-nube/blob/main/K6/2escalamiento.js) - Ramp-up test
- [`/K6/3sostenidaCorta.js`](https://github.com/danrulloa/misw4204-2025-15-desarrollo-de-sw-en-la-nube/blob/main/K6/3sostenidaCorta.js) - Sustained load test

### Documentación de Entregas

**Ubicación:** [`/docs/Entrega_1`](https://github.com/danrulloa/misw4204-2025-15-desarrollo-de-sw-en-la-nube/tree/main/docs/Entrega_1)

- [`README.md`](https://github.com/danrulloa/misw4204-2025-15-desarrollo-de-sw-en-la-nube/blob/main/docs/Entrega_1/README.md) - Resumen de la entrega con enlaces a Wiki
- Diagramas e imágenes de arquitectura

---

## Release v1.0.0

La versión estable de esta entrega está disponible en GitHub:

**[Release v1.0.0](https://github.com/danrulloa/misw4204-2025-15-desarrollo-de-sw-en-la-nube/releases/tag/v1.0.0)**

**Contenido del release:**
- ✅ Código fuente completo
- ✅ Documentación en Wiki
- ✅ Colecciones Postman
- ✅ Scripts de pruebas de carga (k6)
- ✅ Configuración de infraestructura (Docker Compose)
- ✅ Notas de la versión con changelog

**Formato de versionado:** Semantic Versioning (vX.Y.Z)
- v1.0.0 - Entrega 1: API REST y Procesamiento Asíncrono

---

## Video de Sustentación

**Ubicación:** [`/sustentacion/Entrega_1/`](https://github.com/danrulloa/misw4204-2025-15-desarrollo-de-sw-en-la-nube/tree/main/sustentacion/Entrega_1)

**Contenido del video:**
- Arquitectura de solución propuesta
- Descripción de componentes implementados
- Demostración en vivo:
  - Registro y autenticación de usuarios
  - Upload de video y encolado en RabbitMQ
  - Procesamiento asíncrono por el worker
  - Consulta de video procesado
  - Sistema de votación
  - Rankings dinámicos
- Observabilidad del sistema:
  - Métricas en Grafana
  - Logs en Loki
  - Colas en RabbitMQ Management
- Resultados de pruebas de carga
- Análisis de cuellos de botella
- Conclusiones y próximos pasos

**Duración:** ~15-20 minutos

**Nota:** El enlace al video estará disponible una vez subido a la plataforma correspondiente.

---

## Stack Tecnológico

### Backend y APIs
- **Python 3.12** - Lenguaje principal
- **FastAPI** - Framework web asíncrono
- **Pydantic** - Validación de datos
- **JWT (PyJWT)** - Autenticación y autorización
- **SQLAlchemy** - ORM para PostgreSQL
- **Alembic** - Migraciones de base de datos

### Bases de Datos
- **PostgreSQL 15** - Base de datos relacional (2 instancias)

### Procesamiento Asíncrono
- **Celery** - Task queue distribuido
- **RabbitMQ 3.10** - Message broker
- **FFmpeg** - Procesamiento de video

### Infraestructura
- **Docker** - Containerización
- **Docker Compose** - Orquestación de servicios
- **Nginx 1.25** - Reverse proxy y balanceador de carga
- **Ubuntu** - Base images

### Observabilidad
- **Grafana 11.2.0** - Visualización y dashboards
- **Prometheus** - Métricas de servicios
- **Loki 2.9.4** - Agregación de logs
- **Promtail 2.9.4** - Recolección de logs
- **Exportadores:** nginx-exporter, pg-exporter, cAdvisor

### Testing y Calidad
- **pytest** - Testing framework
- **pytest-cov** - Cobertura de código
- **k6** - Pruebas de carga
- **Postman/Newman** - Testing de API
- **SonarQube** - Análisis estático de código

---

## Características Técnicas Destacadas

### Escalabilidad
- ✅ Arquitectura de microservicios
- ✅ Procesamiento asíncrono desacoplado
- ✅ Workers escalables horizontalmente
- ✅ Pool de conexiones optimizado
- ✅ Preparado para balanceo de carga

### Seguridad
- ✅ Autenticación JWT con refresh tokens
- ✅ Hashing de contraseñas con bcrypt
- ✅ Validación de ownership en recursos
- ✅ Nginx con filesystem read-only
- ✅ Red interna aislada sin acceso externo
- ✅ Secrets en variables de entorno

### Confiabilidad
- ✅ Dead Letter Queues para manejo de fallos
- ✅ Reintentos automáticos con backoff
- ✅ Health checks en servicios críticos
- ✅ Restart policies configuradas
- ✅ Colas durables con persistencia
- ✅ Transacciones ACID en PostgreSQL

### Observabilidad
- ✅ Métricas en tiempo real (Prometheus)
- ✅ Logs agregados y centralizados (Loki)
- ✅ Dashboards personalizables (Grafana)
- ✅ Correlation IDs para trazabilidad
- ✅ Métricas de negocio y técnicas
- ✅ Alertas configurables

### Calidad de Código
- ✅ Cobertura de pruebas >80%
- ✅ Tests automatizados (95 tests en core)
- ✅ Análisis con SonarQube
- ✅ Quality gate: PASSED
- ✅ Type hints en Python
- ✅ Linting y formateo consistente

### Portabilidad
- ✅ Containerización completa con Docker
- ✅ Orquestación reproducible (Docker Compose)
- ✅ Configuración por variables de entorno
- ✅ Sin dependencias del sistema host
- ✅ Documentación detallada de setup

---

## Acceso a Servicios (Local)

Una vez levantado el sistema con `docker compose up -d`:

| Servicio | URL | Credenciales | Descripción |
|----------|-----|--------------|-------------|
| Swagger API Core | http://localhost:8080/api/docs | - | Documentación interactiva |
| Swagger Auth | http://localhost:8080/auth/docs | - | Documentación de autenticación |
| RabbitMQ Management | http://localhost:15672 | rabbit / rabbitpass | Gestión de colas |
| Grafana | http://localhost:8080/grafana/ | admin / admin | Dashboards y métricas |

**Guía completa:** [Cómo Iniciar](Cómo-Iniciar)

---

## Próximos Pasos (Entregas Futuras)

### Entrega 2: Migración a Cloud

**Objetivos:**
- Desplegar en AWS (EC2, RDS, S3, ELB)
- Implementar Auto Scaling
- Configurar CloudWatch para monitoreo
- Integrar CloudFront CDN
- Implementar CI/CD con GitHub Actions

### Entrega 3: Optimización y Mejoras

**Objetivos:**
- Implementar caching con Redis
- Optimizar queries de base de datos
- Implementar rate limiting
- Mejorar seguridad (WAF, secrets management)
- Implementar disaster recovery

---

## Estructura del Repositorio

```
.
├── core/                      # API principal (FastAPI)
│   ├── app/                   # Código de la aplicación
│   ├── storage/               # Almacenamiento de videos
│   ├── tests/                 # Tests unitarios (95 tests)
│   ├── Dockerfile             # Imagen Docker
│   ├── requirements.txt       # Dependencias Python
│   └── README.md              # Guía de desarrollo local
├── auth_service/              # Servicio de autenticación
│   ├── app/                   # Código de autenticación
│   ├── tests/                 # Tests unitarios
│   ├── Dockerfile             # Imagen Docker
│   └── README.md              # Guía de desarrollo local
├── worker/                    # Worker de procesamiento (Celery)
│   ├── tasks/                 # Tareas de Celery
│   ├── assets/                # Marca de agua y cortinillas
│   ├── Dockerfile             # Imagen Docker
│   └── README.md              # Guía de desarrollo local
├── nginx/                     # Configuración de Nginx
│   └── nginx.conf             # Reverse proxy config
├── rabbitmq/                  # Configuración de RabbitMQ
│   ├── definitions.json       # Topología de colas
│   └── ARQUITECTURA_RABBITMQ.md
├── observability/             # Stack de observabilidad
│   ├── grafana/               # Configuración de Grafana
│   ├── prometheus/            # Configuración de Prometheus
│   ├── loki/                  # Configuración de Loki
│   └── promtail/              # Configuración de Promtail
├── collections/               # Colección de Postman
│   ├── ANB_Basketball_API.postman_collection.json
│   ├── ANB_Basketball_API.postman_environment.json
│   └── README.md              # Guía de uso
├── capacity-planning/         # Plan de pruebas de carga
│   └── plan_de_pruebas.md     # Análisis de capacidad
├── K6/                        # Scripts de pruebas con k6
│   ├── 1sanidad.js            # Smoke test
│   ├── 2escalamiento.js       # Ramp-up test
│   └── 3sostenidaCorta.js     # Sustained load
├── docs/                      # Documentación del proyecto
│   └── Entrega_1/             # Documentación Entrega 1
│       ├── README.md          # Resumen con enlaces a Wiki
│       └── (diagramas)        # Imágenes de arquitectura
├── sustentacion/              # Videos de sustentación
│   └── Entrega_1/             # Sustentación Entrega 1
├── compose.yaml               # Orquestación de servicios (15 contenedores)
├── .gitignore                 # Archivos excluidos de Git
└── README.md                  # Este archivo (documentación principal)
```

---

## Comandos Útiles

### Levantar el Sistema

```bash
# Clonar repositorio
git clone https://github.com/danrulloa/misw4204-2025-15-desarrollo-de-sw-en-la-nube.git
cd misw4204-2025-15-desarrollo-de-sw-en-la-nube

# Levantar todos los servicios
docker compose up -d

# Verificar estado
docker compose ps

# Cargar datos de prueba (opcional)
docker compose exec anb_api python seed_data.py
```

### Ver Logs

```bash
# Logs de todos los servicios
docker compose logs -f

# Logs de un servicio específico
docker compose logs -f anb_api
docker compose logs -f worker
docker compose logs -f rabbitmq
```

### Ejecutar Tests

```bash
# Tests unitarios de API Core
docker compose exec anb_api pytest

# Con cobertura
docker compose exec anb_api pytest --cov=app

# Tests unitarios de Auth Service
docker compose exec anb-auth-service pytest
```

### Ejecutar Pruebas de Carga

```bash
# Obtener token JWT primero (ver guía en Wiki)

# Smoke test
k6 run K6/1sanidad.js \
  -e BASE_URL=http://localhost:8080 \
  -e FILE_PATH=K6/testVideo.mp4 \
  -e ACCESS_TOKEN=<your-token>

# Ramp-up test
k6 run K6/2escalamiento.js \
  -e BASE_URL=http://localhost:8080 \
  -e FILE_PATH=K6/testVideo.mp4 \
  -e ACCESS_TOKEN=<your-token>
```

### Escalar Workers

```bash
# Escalar a 3 workers
docker compose up -d --scale worker=3

# Verificar
docker compose ps worker
```

### Detener el Sistema

```bash
# Detener servicios (mantiene volúmenes)
docker compose down

# Detener y eliminar volúmenes (borra base de datos)
docker compose down -v
```

---

## Recursos y Enlaces

### Repositorio y Releases

- **[Repositorio GitHub](https://github.com/danrulloa/misw4204-2025-15-desarrollo-de-sw-en-la-nube)** - Código fuente completo
- **[Release v1.0.0](https://github.com/danrulloa/misw4204-2025-15-desarrollo-de-sw-en-la-nube/releases/tag/1.0.0)** - Versión estable de Entrega 1
- **[Wiki del Proyecto](https://github.com/danrulloa/misw4204-2025-15-desarrollo-de-sw-en-la-nube/wiki)** - Documentación completa

### Documentación Principal

- **[README.md](https://github.com/danrulloa/misw4204-2025-15-desarrollo-de-sw-en-la-nube#readme)** - Documentación principal del proyecto
- **[Cómo Iniciar](Cómo-Iniciar)** - Guía de instalación y configuración
- **[Arquitectura](Arquitectura-Descripción)** - Descripción del sistema

### Testing y Quality

- **[Testing](Testing)** - Pruebas unitarias y Postman
- **[Colecciones Postman](https://github.com/danrulloa/misw4204-2025-15-desarrollo-de-sw-en-la-nube/tree/main/collections)** - Tests automatizados de API

### Pruebas de Carga

- **[Plan de Pruebas](Pruebas-Plan)** - Plan de análisis de capacidad
- **[Escenario 1](Pruebas-Escenario-1)** - Resultados de Capa Web

---

## Evaluación de la Entrega

**Total:** 100%

| Componente | Peso | Estado | Evidencia |
|------------|------|--------|-----------|
| **API RESTful** | 40% | ✅ Completado | 9 endpoints, Swagger docs, validación |
| **Autenticación y seguridad** | 5% | ✅ Completado | JWT con refresh tokens |
| **Procesamiento asíncrono** | 20% | ✅ Completado | Celery + RabbitMQ + DLQ |
| **Gestión de archivos** | 5% | ✅ Completado | Storage + FFmpeg processing |
| **Despliegue y entorno** | 10% | ✅ Completado | Docker Compose con 15 servicios |
| **Documentación** | 10% | ✅ Completado | Wiki completa, diagramas, SonarQube |
| **Pruebas de carga** | 10% | ✅ Completado | Plan + scripts k6 + resultados |

**Resultado:** ✅ **ENTREGA COMPLETA**