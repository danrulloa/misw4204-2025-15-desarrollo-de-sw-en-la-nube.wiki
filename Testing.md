# Testing

Esta página describe las estrategias de testing del sistema ANB Rising Stars Showcase, incluyendo pruebas unitarias, pruebas de integración con Postman, y análisis de calidad de código con SonarQube.

---

## Pruebas Unitarias

### Cobertura de Código

El sistema mantiene una cobertura de código superior al 80% en Core API y Auth Service.

### Ejecución de Pruebas

#### Entrega 1: Docker Compose Local

```bash
# Pruebas del Core API
docker compose exec anb_api pytest --cov=app tests/

# Pruebas del Auth Service
docker compose exec anb_auth pytest --cov=app tests/

# Ver cobertura detallada
docker compose exec anb_api pytest --cov=app --cov-report=html tests/
```

#### Entrega 2-3: AWS EC2

```bash
# Conectarse a la instancia
ssh -i your-key.pem ubuntu@<instance-ip>

# Ejecutar pruebas
docker compose exec anb_api pytest --cov=app tests/
docker compose exec anb_auth pytest --cov=app tests/
```

### Estructura de Tests

```
core/
├── tests/
│   ├── test_api/
│   │   ├── test_videos.py
│   │   └── test_public.py
│   ├── test_services/
│   │   └── test_storage.py
│   └── test_models/
│       └── test_video.py

auth_service/
├── tests/
│   ├── test_api/
│   │   └── test_auth.py
│   └── test_models/
│       └── test_user.py
```

---

## Pruebas con Postman

### Colección de Postman

Una colección completa de Postman está disponible en el repositorio:

**Ubicación:** [`/collections/ANB_Basketball_API.postman_collection.json`](https://github.com/danrulloa/misw4204-2025-15-desarrollo-de-sw-en-la-nube/tree/main/collections)

### Configuración

1. Importar la colección en Postman
2. Importar el environment: `ANB_Basketball_API.postman_environment.json`
3. Configurar variables:
   - `base_url`: URL base del API (http://localhost:8080 para Entrega 1)
   - `access_token`: Token JWT (se actualiza automáticamente después del login)

### Endpoints Incluidos

**Autenticación:**
- `POST /auth/api/v1/signup` - Registro de usuario
- `POST /auth/api/v1/login` - Inicio de sesión
- `POST /auth/api/v1/refresh` - Renovar token
- `GET /auth/api/v1/me` - Información del usuario

**Videos:**
- `POST /api/videos/upload` - Subir video
- `GET /api/videos` - Listar videos
- `GET /api/videos/{id}` - Detalle de video
- `DELETE /api/videos/{id}` - Eliminar video

**Público:**
- `GET /api/public/videos` - Listar videos públicos
- `GET /api/public/videos/{id}` - Detalle de video público
- `POST /api/public/videos/{id}/vote` - Votar por video
- `GET /api/public/rankings` - Ver rankings

### Tests Automatizados

La colección incluye tests automatizados que verifican:
- Códigos de estado HTTP correctos
- Estructura de respuestas JSON
- Validación de esquemas
- Flujos completos (signup → login → upload → vote)

### Ejecución con Newman CLI

```bash
# Instalar Newman
npm install -g newman

# Ejecutar colección
newman run collections/ANB_Basketball_API.postman_collection.json \
  -e collections/ANB_Basketball_API.postman_environment.json \
  -r cli,html

# Ver reporte HTML
open newman-report.html
```

---

## Análisis de Calidad de Código con SonarQube

### Configuración

SonarQube se ejecuta en un contenedor Docker y analiza el código de los siguientes servicios:
- Core API
- Auth Service
- Worker

### Ejecución del Análisis

#### Entrega 1: Docker Compose Local

```bash
# Levantar SonarQube
docker compose up -d sonarqube

# Ejecutar análisis del Core API
docker compose exec sonar-scanner sonar-scanner \
  -Dsonar.projectKey=anb-core-api \
  -Dsonar.sources=core/app \
  -Dsonar.host.url=http://sonarqube:9000

# Ejecutar análisis del Auth Service
docker compose exec sonar-scanner sonar-scanner \
  -Dsonar.projectKey=anb-auth-service \
  -Dsonar.sources=auth_service/app \
  -Dsonar.host.url=http://sonarqube:9000
```

#### Entrega 2-3: AWS EC2

```bash
# Conectarse a la instancia
ssh -i your-key.pem ubuntu@<instance-ip>

# Ejecutar análisis (similar a Entrega 1)
docker compose exec sonar-scanner sonar-scanner ...
```

### Acceso a SonarQube

**Entrega 1:** http://localhost:9000
- Usuario: `admin`
- Contraseña: `admin`

**Entrega 2-3:** `http://<instance-ip>:9000`
- Usuario: `admin`
- Contraseña: `admin`

### Métricas Evaluadas

**Quality Gate:**
- PASSED: El código cumple con los estándares de calidad
- FAILED: El código no cumple con los estándares de calidad

**Cobertura de Código:**
- Objetivo: ≥80%
- Estado actual: >80% en Core API y Auth Service

**Bugs:**
- Bugs críticos: 0
- Bugs mayores: Reducidos en cada entrega

**Vulnerabilidades:**
- Vulnerabilidades críticas: 0
- Vulnerabilidades mayores: Corregidas

**Code Smells:**
- Code smells críticos: Reducidos
- Code smells mayores: En proceso de corrección

**Deuda Técnica:**
- Tiempo estimado para corregir todos los code smells
- Objetivo: Minimizar la deuda técnica

### Resultados por Entrega

#### Entrega 1

- Quality Gate: PASSED
- Cobertura: >80%
- Bugs críticos: 0
- Vulnerabilidades críticas: 0
- Code smells: Algunos identificados

#### Entrega 2

- Quality Gate: PASSED
- Cobertura: >80%
- Bugs críticos: 0
- Vulnerabilidades críticas: 0
- Code smells: Reducidos (correcciones en Worker y auth_service)

#### Entrega 3

- Quality Gate: PASSED
- Cobertura: >80%
- Bugs críticos: 0
- Vulnerabilidades críticas: 0
- Code smells: Continuamente mejorados

---

## Estrategia de Testing

### Pruebas Unitarias

Las pruebas unitarias se ejecutan en el pipeline de CI/CD (si está configurado) y localmente durante el desarrollo. Cubren:
- Lógica de negocio
- Validaciones
- Manejo de errores
- Operaciones de base de datos (con mocks)

### Pruebas de Integración

Las pruebas de integración se ejecutan con Postman/Newman y cubren:
- Flujos completos de usuario
- Integración entre servicios
- Validación de contratos de API

### Pruebas de Carga

Las pruebas de carga se ejecutan con k6 para evaluar:
- Capacidad del sistema
- Rendimiento bajo carga
- Escalabilidad

Ver [Plan de Pruebas](Pruebas-Plan) para más detalles.

---

## Enlaces Relacionados

* [Documentación de API](Arquitectura-API-Documentation) - Especificación de endpoints
* [Plan de Pruebas](Pruebas-Plan) - Pruebas de carga
* [Entrega 1](Entrega-1) - Testing en ambiente local
* [Entrega 2](Entrega-2) - Testing en AWS EC2
* [Entrega 3](Entrega-3) - Testing con escalabilidad automática

---

**Última actualización:** Noviembre 2025