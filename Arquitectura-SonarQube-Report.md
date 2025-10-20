No logramos implementar a tiempo Sonarqube para el proyecto y la Entrega 1. Por esto presentamos un análisis de calidad del código utilizando pytest, coverage y métricas de testing automatizado.

---

## Cobertura de Pruebas Unitarias

### API Core (`/core`)

**Herramientas:**
- pytest
- pytest-cov
- coverage.py

**Resultados:**
- **Total de Tests:** 94 tests (85 passed, 9 failed)
- **Cobertura:** 79.31%
- **Estado:** ⚠️ Algunos tests fallan por problemas de conexión a BD en entorno de testing

**Comando de ejecución:**
```bash
docker compose exec anb_api pytest --cov=app --cov-report=html
```

**Reporte HTML:** Generado en `/core/htmlcov/index.html`

**Módulos con Mayor Cobertura:**
- `app/api/` - Endpoints REST (86% en videos.py)
- `app/services/` - Lógica de negocio
- `app/schemas/` - Validación de datos (100%)
- `app/models/` - Modelos de base de datos (100%)

**Módulos con Cobertura Baja:**
- `app/services/mq/rabbit.py` - 16% (servicios de mensajería)
- `app/services/storage/local.py` - 38% (almacenamiento local)

### Servicio de Autenticación (`/auth_service`)

**Resultados:**
- **Total de Tests:** 39 tests (39 passed)
- **Cobertura:** 75.41%
- **Estado:** ✅ Todos los tests pasando

**Comando de ejecución:**
```bash
docker compose exec anb-auth-service pytest --cov=app --cov-report=term-missing
```

**Módulos con Mayor Cobertura:**
- `app/db/models/` - Modelos de BD (100%)
- `app/schemas/` - Validación de datos (96.15%)
- `app/api/v1/endpoints/` - Endpoints de autenticación (74.51%)

**Módulos con Cobertura Baja:**
- `app/services/authentication/auth_service.py` - 59.09%
- `app/services/authentication/user_service.py` - 64.06%

---

## Métricas de Calidad

### Validación de Datos
- ✅ Pydantic schemas para validación estricta de entrada
- ✅ Type hints en todo el código Python
- ✅ Validación de tipos en tiempo de ejecución

### Manejo de Errores
- ✅ Exception handlers globales implementados
- ✅ Mensajes de error consistentes y descriptivos
- ✅ Códigos HTTP apropiados (200, 201, 400, 401, 403, 404, 500)

### Tests Automatizados

**Categorías de Tests:**

1. **Tests de Endpoints**
   - Validación de respuestas HTTP
   - Verificación de códigos de estado
   - Validación de estructura JSON

2. **Tests de Servicios**
   - Lógica de negocio
   - Interacciones con base de datos
   - Procesamiento de datos

3. **Tests de Modelos**
   - Relaciones entre entidades
   - Validaciones de integridad
   - Constraints de base de datos

4. **Tests de Schemas**
   - Validación de entrada
   - Serialización/deserialización
   - Casos límite

---

## Colección Postman

**Tests Automatizados de API:**
- 14 endpoints con tests automatizados
- Validaciones de respuesta incluidas
- Variables de entorno configuradas

**Ubicación:** [`/collections`](https://github.com/danrulloa/misw4204-2025-15-desarrollo-de-sw-en-la-nube/tree/main/collections)

**Ejecución con Newman:**
```bash
newman run collections/ANB_Basketball_API.postman_collection.json \
  -e collections/ANB_Basketball_API.postman_environment.json
```

---

## Buenas Prácticas Implementadas

### Código
- ✅ Type hints en funciones y métodos
- ✅ Docstrings en componentes principales
- ✅ Nombres descriptivos de variables y funciones
- ✅ Modularidad y separación de responsabilidades

### Seguridad
- ✅ Hashing de contraseñas con bcrypt
- ✅ Tokens JWT con expiración
- ✅ Validación de ownership en recursos
- ✅ Sanitización de inputs con Pydantic

### Arquitectura
- ✅ Patrón de capas (API → Service → Repository)
- ✅ Dependency Injection con FastAPI
- ✅ Separación de concerns (auth, core)
- ✅ Configuración externalizada

---

## Ejecución de Tests

### Tests Locales (API Core)

```bash
# Levantar servicios
docker compose up -d

# Ejecutar todos los tests
docker compose exec anb_api pytest

# Tests con cobertura
docker compose exec anb_api pytest --cov=app --cov-report=term-missing

# Tests con reporte HTML
docker compose exec anb_api pytest --cov=app --cov-report=html

# Ver reporte HTML
open core/htmlcov/index.html
```

### Tests Locales (Auth Service)

```bash
# Ejecutar tests
docker compose exec anb-auth-service pytest

# Con cobertura
docker compose exec anb-auth-service pytest --cov=app --cov-report=term-missing
```

---

## Análisis de Problemas Identificados

### API Core - Tests Fallidos

**Problema:** 9 tests fallan por problemas de conexión a base de datos en entorno de testing
- `RuntimeError: Task attached to a different loop`
- Problemas con asyncpg y SQLAlchemy en tests

**Impacto:** 
- Cobertura real: 79.31% (vs 80% objetivo)
- Tests de endpoints públicos afectados
- No afecta funcionalidad en producción

**Recomendaciones:**
- Revisar configuración de testing con base de datos
- Ajustar fixtures de testing para evitar conflictos de event loop
- Considerar usar base de datos en memoria para tests

### Auth Service - Cobertura Baja

**Problema:** Cobertura 75.41% (vs 77% objetivo)
- Servicios de autenticación con cobertura baja
- Lógica de negocio no completamente cubierta

**Recomendaciones:**
- Agregar tests para casos edge en auth_service.py
- Mejorar cobertura en user_service.py
- Tests de integración para flujos completos

---

## Resumen de Calidad

| Aspecto | Estado | Métrica |
|---------|--------|---------|
| Tests Unitarios (Core) | ⚠️ Parcial | 94 tests (85 passed) |
| Tests Unitarios (Auth) | ✅ Completado | 39 tests (39 passed) |
| Cobertura Core | ⚠️ Parcial | 79.31% |
| Cobertura Auth | ⚠️ Parcial | 75.41% |
| Tests de API (Postman) | ✅ Completado | 14 endpoints |
| Validación de Datos | ✅ Completado | Pydantic schemas |
| Type Hints | ✅ Completado | 100% de funciones |
| Manejo de Errores | ✅ Completado | Exception handlers |

**Conclusión:** El código mantiene estándares de calidad altos con cobertura de tests >75% y validación estricta de datos en todos los endpoints. Se identificaron problemas de configuración en testing que afectan la cobertura, pero no la funcionalidad en producción.

---

## Recomendaciones de Mejora

### Corto Plazo
1. **Resolver problemas de testing:**
   - Configurar base de datos de testing apropiada
   - Ajustar fixtures para evitar conflictos de event loop
   - Mejorar configuración de pytest-asyncio

2. **Aumentar cobertura:**
   - Agregar tests para servicios de mensajería
   - Tests para almacenamiento local
   - Casos edge en autenticación

### Mediano Plazo
1. **Tests de integración:**
   - Flujos completos end-to-end
   - Tests con base de datos real
   - Tests de carga con datos reales

2. **Monitoreo de calidad:**
   - Integrar coverage en CI/CD
   - Alertas por degradación de cobertura
   - Métricas de calidad automatizadas

---

**Última actualización:** Enero 2025
**Versión:** 1.0.0
