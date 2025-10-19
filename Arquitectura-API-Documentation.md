# Arquitectura - Documentación de API

Documentación completa de los endpoints REST disponibles en el sistema ANB Rising Stars Showcase.

---

## Información General

El sistema expone dos APIs principales:

- **Core API** (`/api/*`): Endpoints para gestión de videos y consultas públicas
- **Auth Service** (`/auth/api/v1/*`): Endpoints de autenticación y gestión de usuarios

Todas las APIs están implementadas con **FastAPI** y generan documentación automática con **OpenAPI/Swagger**.

---

## Acceso a la Documentación Interactiva

### Core API
- **Swagger UI:** http://localhost:8080/api/docs
- **ReDoc:** http://localhost:8080/api/redoc
- **OpenAPI JSON:** http://localhost:8080/api/openapi.json

### Auth Service
- **Swagger UI:** http://localhost:8080/auth/docs
- **ReDoc:** http://localhost:8080/auth/redoc
- **OpenAPI JSON:** http://localhost:8080/auth/openapi.json

---

## Autenticación

Los endpoints protegidos requieren un token JWT en el header `Authorization`:

```
Authorization: Bearer <access_token>
```

**Obtención del token:**
1. Registrarse con `POST /auth/api/v1/signup`
2. Autenticarse con `POST /auth/api/v1/login`
3. Usar el `access_token` retornado en las peticiones

**Renovación del token:**
- Usar `POST /auth/api/v1/refresh` con el `refresh_token` para obtener un nuevo `access_token`

---

## Auth Service Endpoints

### POST /auth/api/v1/signup

**Descripción:** Registra un nuevo jugador en el sistema

**Autenticación:** No requerida

**Request Body:**
```json
{
  "first_name": "string",
  "last_name": "string",
  "email": "user@example.com",
  "password1": "string",
  "password2": "string",
  "city": "string",
  "country": "string"
}
```

**Validaciones:**
- Las contraseñas deben coincidir
- Contraseña mínimo 8 caracteres
- Email debe ser válido

**Respuesta exitosa (201):**
```json
{
  "email": "user@example.com",
  "message": "Usuario creado exitosamente",
  "user_id": "uuid"
}
```

**Errores posibles:**
- `400`: Contraseñas no coinciden o validación fallida
- `409`: Email ya registrado

---

### POST /auth/api/v1/login

**Descripción:** Autentica un usuario y retorna tokens de acceso

**Autenticación:** No requerida

**Request Body (form-data):**
```
username: user@example.com
password: string
```

**Respuesta exitosa (200):**
```json
{
  "access_token": "eyJ0eXAiOiJKV1QiLCJhbGc...",
  "expires_in_access": "2025-03-15T15:30:00",
  "refresh_token": "eyJ0eXAiOiJKV1QiLCJhbGc...",
  "expires_in_refresh": "2025-03-22T14:30:00",
  "token_type": "Bearer"
}
```

**Payload del access_token:**
```json
{
  "sub": "user@example.com",
  "user_id": "uuid",
  "tenant_id": "tenant_uuid",
  "permissions": ["permission1", "permission2"],
  "first_name": "string",
  "last_name": "string",
  "city": "string",
  "exp": 1234567890,
  "iat": 1234567890
}
```

**Errores posibles:**
- `401`: Credenciales inválidas

---

### POST /auth/api/v1/refresh

**Descripción:** Genera un nuevo access_token usando un refresh_token válido

**Autenticación:** No requerida (usa refresh_token)

**Request Body:**
```json
{
  "refresh_token": "eyJ0eXAiOiJKV1QiLCJhbGc..."
}
```

**Respuesta exitosa (200):**
```json
{
  "access_token": "eyJ0eXAiOiJKV1QiLCJhbGc...",
  "expires_in": "2025-03-15T15:30:00",
  "token_type": "Bearer"
}
```

**Errores posibles:**
- `401`: Refresh token inválido o sesión no encontrada

---

### GET /auth/api/v1/status

**Descripción:** Verifica el estado del servicio de autenticación

**Autenticación:** No requerida

**Respuesta exitosa (200):**
```json
{
  "status": "ok",
  "message": "Auth service is running 🚀"
}
```

---

## Core API - Endpoints Autenticados

### POST /api/videos/upload

**Descripción:** Subir un nuevo video para procesamiento

**Autenticación:** Requerida (JWT Bearer Token)

**Request (multipart/form-data):**
- `video_file`: Archivo de video (File)
- `title`: Título del video (string)

**Validaciones:**
- Formatos permitidos: MP4, AVI, MOV
- Tamaño máximo: 100 MB
- Duración mínima: 20 segundos
- Duración máxima: 60 segundos

**Respuesta exitosa (201):**
```json
{
  "message": "Video subido correctamente. Procesamiento en curso.",
  "video_id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
  "task_id": "req-abc123def456"
}
```

**Headers de respuesta:**
- `Location`: /api/videos/{video_id}

**Errores posibles:**
- `400`: Formato no permitido
- `401`: Token inválido o expirado
- `413`: Archivo supera el tamaño máximo
- `502`: No se pudo encolar el procesamiento

---

### GET /api/videos

**Descripción:** Lista los videos del usuario autenticado

**Autenticación:** Requerida (JWT Bearer Token)

**Query Parameters:**
- `limit`: Número máximo de resultados (default: 20)
- `offset`: Número de resultados a saltar (default: 0)

**Respuesta exitosa (200):**
```json
[
  {
    "video_id": "uuid",
    "title": "Mi mejor tiro de 3",
    "status": "processed",
    "uploaded_at": "2025-03-10T14:30:00",
    "processed_at": "2025-03-10T14:35:00",
    "processed_url": null
  }
]
```

**Estados posibles del video:**
- `uploaded`: Video subido, pendiente de procesamiento
- `processing`: Video en procesamiento
- `processed`: Video procesado y listo
- `failed`: Error en el procesamiento

**Errores posibles:**
- `401`: Token inválido o expirado

---

### GET /api/videos/{video_id}

**Descripción:** Consulta el detalle de un video propio

**Autenticación:** Requerida (JWT Bearer Token)

**Path Parameters:**
- `video_id`: UUID del video

**Respuesta exitosa (200):**
```json
{
  "video_id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
  "title": "Tiros de tres en movimiento",
  "status": "processed",
  "uploaded_at": "2025-03-15T14:22:00",
  "processed_at": "2025-03-15T15:10:00",
  "original_url": null,
  "processed_url": null,
  "votes": 0
}
```

**Errores posibles:**
- `401`: Token inválido o expirado
- `403`: El video no pertenece al usuario
- `404`: Video no encontrado

---

### DELETE /api/videos/{video_id}

**Descripción:** Elimina un video propio (solo si no está procesado)

**Autenticación:** Requerida (JWT Bearer Token)

**Path Parameters:**
- `video_id`: UUID del video

**Respuesta exitosa (200):**
```json
{
  "message": "El video ha sido eliminado exitosamente.",
  "video_id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890"
}
```

**Restricciones:**
- No se pueden eliminar videos con `status=processed`

**Errores posibles:**
- `400`: El video ya está listo para votación
- `401`: Token inválido o expirado
- `403`: El video no pertenece al usuario
- `404`: Video no encontrado

---

## Core API - Endpoints Públicos

### GET /api/public/videos

**Descripción:** Lista todos los videos procesados disponibles para votación

**Autenticación:** No requerida

**Query Parameters:**
- `city`: Filtrar por ciudad (opcional)
- `limit`: Número máximo de resultados (default: 50, max: 100)
- `offset`: Número de resultados a saltar (default: 0)

**Estado actual:** `501 NOT_IMPLEMENTED` - Endpoint planificado para entregas futuras

**Respuesta planificada (200):**
```json
[
  {
    "video_id": "uuid",
    "title": "Tiros de tres en movimiento",
    "player_name": "Pedro López",
    "city": "Bogotá",
    "processed_url": null,
    "votes": 125
  }
]
```

---

### GET /api/public/videos/{video_id}

**Descripción:** Obtiene el detalle de un video público específico

**Autenticación:** No requerida

**Path Parameters:**
- `video_id`: UUID del video

**Respuesta exitosa (200):**
```json
{
  "video_id": "uuid",
  "title": "Tiros de tres en movimiento",
  "player_name": "Pedro López",
  "city": "Bogotá",
  "processed_url": null,
  "votes": 125
}
```

**Errores posibles:**
- `404`: Video no encontrado o no está disponible públicamente

---

### POST /api/public/videos/{video_id}/vote

**Descripción:** Permite a un usuario registrado votar por un video público

**Autenticación:** Requerida (JWT Bearer Token)

**Path Parameters:**
- `video_id`: UUID del video

**Estado actual:** `501 NOT_IMPLEMENTED` - Endpoint planificado para entregas futuras

**Respuesta planificada (201):**
```json
{
  "message": "Voto registrado exitosamente"
}
```

**Restricciones planificadas:**
- Solo se puede votar por videos con `status=processed`
- Un usuario solo puede votar una vez por video (constraint único)

**Errores planificados:**
- `400`: Ya has votado por este video
- `401`: Token inválido
- `404`: Video no encontrado

---

### GET /api/public/rankings

**Descripción:** Obtiene el ranking de jugadores ordenado por número de votos

**Autenticación:** No requerida

**Query Parameters:**
- `city`: Filtrar ranking por ciudad (opcional)
- `limit`: Número de posiciones a mostrar (default: 10, max: 100)

**Estado actual:** `501 NOT_IMPLEMENTED` - Endpoint planificado para entregas futuras

**Respuesta planificada (200):**
```json
{
  "rankings": [
    {
      "position": 1,
      "username": "Pedro López",
      "city": "Bogotá",
      "votes": 1530
    },
    {
      "position": 2,
      "username": "Ana Martínez",
      "city": "Medellín",
      "votes": 1495
    }
  ],
  "total": 2
}
```

---

## Core API - Health Checks

### GET /api/

**Descripción:** Información básica de la API

**Autenticación:** No requerida

**Respuesta (200):**
```json
{
  "message": "ANB Rising Stars Showcase API",
  "version": "v1",
  "status": "running"
}
```

---

### GET /api/health

**Descripción:** Health check del servicio

**Autenticación:** No requerida

**Respuesta (200):**
```json
{
  "status": "healthy"
}
```