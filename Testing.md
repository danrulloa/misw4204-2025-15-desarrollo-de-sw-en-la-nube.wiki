# Testing

El proyecto incluye testing a nivel de API (Postman/Newman) y pruebas unitarias con pytest para validar la calidad del código.

---

## Pruebas de API con Postman

### Archivos de la Colección

**Ubicación:** [collections/](https://github.com/danrulloa/misw4204-2025-15-desarrollo-de-sw-en-la-nube/tree/main/collections)

| Archivo | Descripción |
|---------|-------------|
| `ANB_Basketball_API.postman_collection.json` | Colección con 14 endpoints y tests automatizados |
| `ANB_Basketball_API.postman_environment.json` | Environment con variables para localhost |

### Endpoints Incluidos en la Colección

**Autenticación (3 endpoints):**
- `POST /auth/api/v1/signup` - Registro de usuarios
- `POST /auth/api/v1/login` - Inicio de sesión
- `POST /auth/api/v1/refresh` - Refrescar token

**Gestión de Videos (4 endpoints):**
- `POST /api/videos/upload` - Subir video
- `GET /api/videos` - Listar mis videos
- `GET /api/videos/{id}` - Consultar video específico
- `DELETE /api/videos/{id}` - Eliminar video

**Endpoints Públicos (3 endpoints):**
- `GET /api/public/videos` - Listar videos públicos
- `POST /api/public/videos/{id}/vote` - Votar por un video
- `GET /api/public/rankings` - Ver rankings

**Health Checks (2 endpoints):**
- `GET /api/health` - Health check API Core
- `GET /auth/api/v1/health` - Health check Auth Service

**Total:** 14 endpoints con tests automatizados

### Variables de Entorno

| Variable | Descripción |
|----------|-------------|
| `base_url` | URL base de la API (default: `http://localhost:8080`) |
| `user_email` | Email generado automáticamente con timestamp |
| `access_token` | Token JWT guardado automáticamente al login |
| `refresh_token` | Token de refresco guardado automáticamente |
| `video_id` | ID del último video subido |

---

## Uso con Postman Desktop

### Importar la Colección

1. Abrir Postman Desktop
2. Click en **Import**
3. Seleccionar ambos archivos:
   - `ANB_Basketball_API.postman_collection.json`
   - `ANB_Basketball_API.postman_environment.json`
4. Seleccionar el environment "ANB Basketball API - Local Environment" en el dropdown superior derecho
5. Ejecutar los requests en orden

### Configurar Archivo de Video

El endpoint `POST /api/videos/upload` requiere un archivo .mp4.

**En Postman UI:**
1. Abrir el request "Subir Video"
2. En la pestaña **Body**, seleccionar el archivo en el campo `video_file`

**En el JSON de la colección:**
1. Editar `ANB_Basketball_API.postman_collection.json`
2. Buscar el request "Subir Video"
3. Actualizar el campo `video_file.src` con la ruta absoluta:

```json
{
  "key": "video_file",
  "type": "file",
  "src": "/ruta/absoluta/a/tu/video.mp4"
}
```

### Tests Automatizados

Cada request incluye tests que validan:
- Códigos de estado HTTP correctos
- Estructura de las respuestas
- Guardado automático de tokens y IDs en variables de entorno

---

## Uso con Newman CLI

### Instalación

```bash
npm install -g newman
```

### Ejecutar la Colección

**Comando básico:**
```bash
newman run ANB_Basketball_API.postman_collection.json \
  -e ANB_Basketball_API.postman_environment.json
```

**Con reportes HTML:**
```bash
# Instalar reporter HTML
npm install -g newman-reporter-htmlextra

# Ejecutar con reporte
newman run ANB_Basketball_API.postman_collection.json \
  -e ANB_Basketball_API.postman_environment.json \
  --reporters cli,htmlextra
```

---

## Pruebas Unitarias

### API Core

**Ubicación:** `core/tests/`

**Archivos de prueba:**
- `test_api_endpoints.py` - Tests de endpoints
- `test_api_videos.py` - Tests de gestión de videos
- `test_auth_middleware.py` - Tests de middleware de autenticación
- `test_config.py` - Tests de configuración
- `test_exception_handlers.py` - Tests de manejo de excepciones
- `test_exceptions.py` - Tests de excepciones personalizadas
- `test_schemas_video.py` - Tests de schemas de videos
- `test_schemas_vote.py` - Tests de schemas de votos

**Total:** 95 tests unitarios

**Configuración:** `core/pytest.ini`

```ini
[pytest]
testpaths = tests
python_files = test_*.py
python_classes = Test*
python_functions = test_*
addopts =
    --verbose
    --strict-markers
    --cov=app
    --cov-report=term-missing
    --cov-report=html
    --cov-fail-under=80
```

**Cobertura mínima:** 80%

### Servicio de Autenticación

**Ubicación:** `auth_service/tests/unit/`

**Archivos de prueba:**
- `test_auth_endpoints.py` - Tests de endpoints de autenticación
- `test_auth_service.py` - Tests del servicio de autenticación
- `test_status.py` - Tests de status endpoints
- `test_user_schemas.py` - Tests de schemas de usuario
- `test_user_service.py` - Tests del servicio de usuarios

**Configuración:** `auth_service/pytest.ini`

**Cobertura:** Configurada en `auth_service/.coveragerc`

Archivos excluidos de cobertura:
- Endpoints no usados en Entrega 1 (groups, permissions, user)
- Servicios de autorización no usados
- Modelos no usados (group, permission)
- Middleware de autenticación

---

## Ejecutar Pruebas Unitarias

### Desde la Raíz del Proyecto (Docker)

**API Core:**
```bash
docker compose exec anb_api pytest
```

**Con cobertura:**
```bash
docker compose exec anb_api pytest --cov=app
```

**Reporte HTML de cobertura:**
```bash
docker compose exec anb_api pytest --cov=app --cov-report=html
```

El reporte HTML se genera en `core/htmlcov/index.html`

**Servicio de Autenticación:**
```bash
docker compose exec anb-auth-service pytest
```

### Desarrollo Local (sin Docker)

**Requisitos:**
- Python 3.12
- Entorno virtual activado
- Dependencias instaladas (`pip install -r requirements.txt`)

**API Core:**
```bash
cd core
pytest
```

**Servicio de Autenticación:**
```bash
cd auth_service
pytest
```

---

## Estructura de Tests

### Tests de API Core

```
core/tests/
├── conftest.py              # Fixtures compartidos
├── test_api_endpoints.py    # Tests de endpoints generales
├── test_api_videos.py       # Tests de gestión de videos
├── test_auth_middleware.py  # Tests de autenticación
├── test_config.py           # Tests de configuración
├── test_exception_handlers.py # Tests de manejo de errores
├── test_exceptions.py       # Tests de excepciones
├── test_schemas_video.py    # Tests de schemas de videos
└── test_schemas_vote.py     # Tests de schemas de votos
```

### Tests de Auth Service

```
auth_service/tests/
├── conftest.py              # Fixtures compartidos
└── unit/
    ├── test_auth_endpoints.py  # Tests de endpoints
    ├── test_auth_service.py    # Tests de lógica de negocio
    ├── test_status.py          # Tests de health checks
    ├── test_user_schemas.py    # Tests de schemas
    └── test_user_service.py    # Tests de servicio de usuarios
```

---

## Comandos Útiles

### Ver cobertura de tests

```bash
# API Core
docker compose exec anb_api pytest --cov=app --cov-report=term-missing

# Auth Service
docker compose exec anb-auth-service pytest --cov=app --cov-report=term-missing
```

### Ejecutar tests específicos

```bash
# Un archivo específico
docker compose exec anb_api pytest tests/test_api_videos.py

# Una función específica
docker compose exec anb_api pytest tests/test_api_videos.py::test_upload_video

# Por marcadores (si están definidos)
docker compose exec anb_api pytest -m "unit"
```

### Modo verbose

```bash
docker compose exec anb_api pytest -v
```

### Ver logs durante tests

```bash
docker compose exec anb_api pytest -s
```

---

## Verificación de Calidad

### Requisitos de Cobertura

**API Core:** Mínimo 80% de cobertura configurado en `pytest.ini`

El comando `pytest --cov-fail-under=80` falla si la cobertura es menor al 80%.

### Archivos Excluidos

**Auth Service** excluye intencionalmente de cobertura:
- Endpoints de grupos y permisos (no usados en Entrega 1)
- Servicios de autorización avanzados
- Modelos relacionados con grupos
- Middleware de autenticación (complejidad de testing con dependencias)

Ver configuración completa en `auth_service/.coveragerc`

---

## Recursos Adicionales

- [Colección Postman](https://github.com/danrulloa/misw4204-2025-15-desarrollo-de-sw-en-la-nube/tree/main/collections)
- [Documentación Swagger - API Core](http://localhost:8080/api/docs)
- [Documentación Swagger - Auth Service](http://localhost:8080/auth/docs)
- [Newman Documentation](https://learning.postman.com/docs/running-collections/using-newman-cli/command-line-integration-with-newman/)
- [Pytest Documentation](https://docs.pytest.org/)
```