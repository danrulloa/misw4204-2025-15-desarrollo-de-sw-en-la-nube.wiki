# Documentación de API

Esta página describe los endpoints de la API REST del sistema ANB Rising Stars Showcase. La API está documentada con OpenAPI/Swagger y está disponible en `/api/docs` y `/auth/docs` cuando el sistema está en ejecución.

---

## Descripción General

El sistema expone dos APIs principales:

1. **Core API** (`/api/*`): Gestión de videos, usuarios y votaciones
2. **Auth Service** (`/auth/api/v1/*`): Autenticación y autorización

Ambas APIs están documentadas con OpenAPI 3.0 y pueden explorarse mediante Swagger UI.

---

## Core API

Base URL: `http://<host>/api`

### Autenticación

Todas las peticiones a endpoints protegidos requieren un token JWT en el header `Authorization`:

```
Authorization: Bearer <token>
```

### Endpoints de Videos

#### POST /api/videos/upload

Sube un video nuevo para procesamiento.

**Headers:**
- `Authorization: Bearer <token>` (requerido)
- `Content-Type: multipart/form-data`

**Body (form-data):**
- `file`: Archivo de video (MP4, AVI, MKV)
- `title`: Título del video (opcional)

**Respuesta 201:**
```json
{
  "id": "uuid",
  "title": "Video Title",
  "status": "uploaded",
  "created_at": "2025-11-08T10:00:00Z"
}
```

**Errores:**
- `401`: No autenticado
- `400`: Archivo inválido o formato no soportado
- `413`: Archivo demasiado grande

#### GET /api/videos

Lista los videos del usuario autenticado.

**Headers:**
- `Authorization: Bearer <token>` (requerido)

**Query Parameters:**
- `status`: Filtrar por estado (uploaded, processing, completed, failed)
- `limit`: Número de resultados (default: 10)
- `offset`: Offset para paginación (default: 0)

**Respuesta 200:**
```json
{
  "videos": [
    {
      "id": "uuid",
      "title": "Video Title",
      "status": "completed",
      "duration_seconds": 30,
      "created_at": "2025-11-08T10:00:00Z"
    }
  ],
  "total": 10,
  "limit": 10,
  "offset": 0
}
```

#### GET /api/videos/{video_id}

Obtiene detalles de un video específico.

**Headers:**
- `Authorization: Bearer <token>` (requerido)

**Respuesta 200:**
```json
{
  "id": "uuid",
  "title": "Video Title",
  "status": "completed",
  "duration_seconds": 30,
  "file_size_mb": 5.2,
  "processed_at": "2025-11-08T10:05:00Z",
  "created_at": "2025-11-08T10:00:00Z"
}
```

**Errores:**
- `404`: Video no encontrado
- `403`: No autorizado para ver este video

#### DELETE /api/videos/{video_id}

Elimina un video y sus archivos asociados.

**Headers:**
- `Authorization: Bearer <token>` (requerido)

**Respuesta 204:** Sin contenido

**Errores:**
- `404`: Video no encontrado
- `403`: No autorizado para eliminar este video

---

### Endpoints Públicos

#### GET /api/public/videos

Lista videos procesados disponibles para votación (público).

**Query Parameters:**
- `city`: Filtrar por ciudad
- `limit`: Número de resultados (default: 10)
- `offset`: Offset para paginación (default: 0)

**Respuesta 200:**
```json
{
  "videos": [
    {
      "id": "uuid",
      "title": "Video Title",
      "player_name": "John Doe",
      "player_city": "Bogotá",
      "total_votes": 42,
      "created_at": "2025-11-08T10:00:00Z"
    }
  ],
  "total": 100,
  "limit": 10,
  "offset": 0
}
```

#### GET /api/public/videos/{video_id}

Obtiene detalles de un video para visualización pública.

**Respuesta 200:**
```json
{
  "id": "uuid",
  "title": "Video Title",
  "player_name": "John Doe",
  "player_city": "Bogotá",
  "player_country": "Colombia",
  "total_votes": 42,
  "duration_seconds": 30,
  "processed_url": "http://.../processed/video.mp4",
  "created_at": "2025-11-08T10:00:00Z"
}
```

#### POST /api/public/videos/{video_id}/vote

Vota por un video (público).

**Body:**
```json
{
  "voter_ip": "192.168.1.1"
}
```

**Respuesta 201:**
```json
{
  "video_id": "uuid",
  "total_votes": 43,
  "voted_at": "2025-11-08T10:10:00Z"
}
```

**Errores:**
- `400`: Ya se votó por este video desde esta IP
- `404`: Video no encontrado o no procesado

#### GET /api/public/rankings

Obtiene rankings de jugadores por ciudad.

**Query Parameters:**
- `city`: Ciudad para el ranking (requerido)
- `limit`: Número de resultados (default: 10)

**Respuesta 200:**
```json
{
  "city": "Bogotá",
  "rankings": [
    {
      "player_name": "John Doe",
      "total_votes": 150,
      "position": 1,
      "videos_count": 3
    },
    {
      "player_name": "Jane Smith",
      "total_votes": 120,
      "position": 2,
      "videos_count": 2
    }
  ],
  "updated_at": "2025-11-08T10:00:00Z"
}
```

---

## Auth Service

Base URL: `http://<host>/auth/api/v1`

### POST /auth/api/v1/signup

Registra un nuevo usuario.

**Body:**
```json
{
  "email": "user@example.com",
  "password": "securepassword",
  "first_name": "John",
  "last_name": "Doe",
  "city": "Bogotá",
  "country": "Colombia"
}
```

**Respuesta 201:**
```json
{
  "id": "uuid",
  "email": "user@example.com",
  "first_name": "John",
  "last_name": "Doe",
  "created_at": "2025-11-08T10:00:00Z"
}
```

**Errores:**
- `400`: Email ya registrado o datos inválidos
- `422`: Error de validación

### POST /auth/api/v1/login

Inicia sesión y obtiene tokens JWT.

**Body:**
```json
{
  "email": "user@example.com",
  "password": "securepassword"
}
```

**Respuesta 200:**
```json
{
  "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "refresh_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "token_type": "bearer",
  "expires_in": 86400
}
```

**Errores:**
- `401`: Credenciales inválidas
- `404`: Usuario no encontrado

### POST /auth/api/v1/refresh

Renueva el access token usando el refresh token.

**Body:**
```json
{
  "refresh_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
}
```

**Respuesta 200:**
```json
{
  "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "token_type": "bearer",
  "expires_in": 86400
}
```

**Errores:**
- `401`: Refresh token inválido o expirado

### GET /auth/api/v1/me

Obtiene información del usuario autenticado.

**Headers:**
- `Authorization: Bearer <token>` (requerido)

**Respuesta 200:**
```json
{
  "id": "uuid",
  "email": "user@example.com",
  "first_name": "John",
  "last_name": "Doe",
  "city": "Bogotá",
  "country": "Colombia",
  "created_at": "2025-11-08T10:00:00Z"
}
```

---

## Códigos de Estado HTTP

El sistema utiliza los siguientes códigos de estado HTTP:

- `200 OK`: Petición exitosa
- `201 Created`: Recurso creado exitosamente
- `204 No Content`: Operación exitosa sin contenido de respuesta
- `400 Bad Request`: Petición inválida
- `401 Unauthorized`: No autenticado o token inválido
- `403 Forbidden`: No autorizado para realizar la acción
- `404 Not Found`: Recurso no encontrado
- `413 Payload Too Large`: Archivo demasiado grande
- `422 Unprocessable Entity`: Error de validación
- `500 Internal Server Error`: Error interno del servidor

---

## Colección Postman

Una colección completa de Postman está disponible en el repositorio:

**Ubicación:** [`/collections/ANB_Basketball_API.postman_collection.json`](https://github.com/danrulloa/misw4204-2025-15-desarrollo-de-sw-en-la-nube/tree/main/collections)

La colección incluye:
- Todos los endpoints documentados
- Variables de entorno configurables
- Tests automatizados
- Ejemplos de peticiones y respuestas

Para más información sobre el uso de la colección, consulta [Testing](Testing).

---

## Swagger/OpenAPI

La documentación interactiva de la API está disponible en:

- **Core API**: `http://<host>/api/docs`
- **Auth Service**: `http://<host>/auth/docs`

Estas interfaces permiten:
- Explorar todos los endpoints disponibles
- Probar peticiones directamente desde el navegador
- Ver esquemas de datos y validaciones
- Descargar especificaciones OpenAPI

---

## Consideraciones de Uso

### Límites de Tamaño

- Tamaño máximo de archivo: 500 MB
- Formatos soportados: MP4, AVI, MKV
- Duración recomendada: 20-60 segundos

### Autenticación

- Los tokens JWT expiran después de 24 horas
- Utiliza refresh tokens para renovar sesiones
- Los tokens se invalidan al cerrar sesión

### Rate Limiting

Actualmente no se implementa rate limiting, pero se recomienda para producción.

---

## Enlaces Relacionados

* [Arquitectura General](Arquitectura-General) - Descripción general del sistema
* [Testing](Testing) - Guía de uso de Postman y pruebas
* [Entrega 1](Entrega-1) - Implementación inicial de la API
* [Entrega 3](Entrega-3) - API con escalabilidad automática

---

**Última actualización:** Noviembre 2025