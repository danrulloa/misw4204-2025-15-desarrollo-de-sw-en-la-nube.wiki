# Arquitectura - Modelo de Datos

Descripción del modelo de datos del sistema ANB Rising Stars Showcase. El sistema utiliza dos bases de datos PostgreSQL separadas: una para autenticación y otra para la lógica de negocio principal.

---

## Diagrama ERD

<img width="1413" height="1012" alt="Modelo de Datos" src="https://github.com/user-attachments/assets/c50e745b-8615-44cf-a405-315aec5f80f7" />

---

## Bases de Datos

### 1. Base de Datos de Autenticación (anb-auth-db)
**Propósito:** Gestión de usuarios, sesiones y tokens JWT

**Tablas:**
- users
- sessions

### 2. Base de Datos Principal (anb-core-db)
**Propósito:** Lógica de negocio (videos y votaciones)

**Tablas:**
- videos
- votes

---

## Entidades - Base de Datos de Autenticación

### Tabla: users

**Descripción:** Almacena información de usuarios registrados en el sistema.

**Columnas:**

| Campo | Tipo | Constraints | Descripción |
|-------|------|-------------|-------------|
| `id` | Integer | PRIMARY KEY, INDEX | ID autoincrementable |
| `email` | String(255) | UNIQUE, INDEX, NOT NULL | Email del usuario (usado para login) |
| `hashed_password` | String(255) | NOT NULL | Contraseña hasheada con bcrypt |
| `first_name` | String(100) | NOT NULL | Nombre del jugador |
| `last_name` | String(100) | NOT NULL | Apellido del jugador |
| `country` | String(100) | NULL | País del jugador |
| `city` | String(100) | NULL | Ciudad del jugador |
| `is_active` | Boolean | NOT NULL, DEFAULT true | Estado del usuario |
| `created_at` | DateTime(TZ) | NOT NULL, DEFAULT now() | Timestamp de creación |
| `tenant_id` | Integer | NOT NULL, DEFAULT 0, INDEX | ID de tenant (multitenancy) |

**Relaciones:**
- `sessions` → 1:N con tabla `sessions`

**Índices:**
- PRIMARY KEY en `id`
- UNIQUE INDEX en `email`
- INDEX en `tenant_id`

---

### Tabla: sessions

**Descripción:** Registra sesiones activas de usuarios con tokens JWT y refresh tokens.

**Columnas:**

| Campo | Tipo | Constraints | Descripción |
|-------|------|-------------|-------------|
| `id` | Integer | PRIMARY KEY, INDEX | ID autoincrementable |
| `user_id` | Integer | FOREIGN KEY (users.id), NOT NULL | ID del usuario propietario |
| `session_token` | Text | NOT NULL | Token JWT de la sesión |
| `refresh_token` | Text | NOT NULL | Refresh token asociado |
| `session_expires_at` | DateTime(TZ) | NOT NULL | Expiración del session token |
| `refresh_expires_at` | DateTime(TZ) | NOT NULL | Expiración del refresh token |
| `created_at` | DateTime(TZ) | NOT NULL, DEFAULT now() | Timestamp de creación |
| `is_active` | Boolean | NOT NULL, DEFAULT true | Estado de la sesión |

**Relaciones:**
- `user` → N:1 con tabla `users`
- `refresh_tokens` → 1:N con tabla `refresh_tokens`

**Foreign Keys:**
- `user_id` REFERENCES `users(id)` ON DELETE CASCADE

---

### Tabla: refresh_tokens

**Descripción:** Almacena refresh tokens individuales asociados a sesiones.

**Columnas:**

| Campo | Tipo | Constraints | Descripción |
|-------|------|-------------|-------------|
| `id` | Integer | PRIMARY KEY, INDEX | ID autoincrementable |
| `session_id` | Integer | FOREIGN KEY (sessions.id), NOT NULL | ID de la sesión |
| `token` | String(255) | UNIQUE, NOT NULL | Refresh token |
| `created_at` | DateTime(TZ) | NOT NULL, DEFAULT now() | Timestamp de creación |
| `expires_at` | DateTime(TZ) | NOT NULL | Timestamp de expiración |
| `is_active` | Boolean | NOT NULL, DEFAULT true | Estado del token |

**Relaciones:**
- `session` → N:1 con tabla `sessions`

**Foreign Keys:**
- `session_id` REFERENCES `sessions(id)` ON DELETE CASCADE

**Índices:**
- PRIMARY KEY en `id`
- UNIQUE INDEX en `token`

---

## Entidades - Base de Datos Principal

### Tabla: videos

**Descripción:** Almacena información de videos subidos por jugadores, incluyendo estados de procesamiento.

**Columnas:**

| Campo | Tipo | Constraints | Descripción |
|-------|------|-------------|-------------|
| `id` | UUID | PRIMARY KEY | ID único del video (UUID v4) |
| `user_id` | String(64) | NOT NULL, INDEX | ID del usuario propietario (del JWT) |
| `player_first_name` | String(100) | NULL | Nombre del jugador (desnormalizado) |
| `player_last_name` | String(100) | NULL | Apellido del jugador (desnormalizado) |
| `player_city` | String(100) | NULL | Ciudad del jugador (desnormalizado) |
| `title` | String(255) | NOT NULL | Título del video |
| `original_filename` | String(255) | NOT NULL | Nombre del archivo original |
| `original_path` | String(500) | NOT NULL | Ruta del video original (relativa) |
| `processed_path` | String(500) | NULL | Ruta del video procesado (relativa) |
| `status` | Enum | NOT NULL, INDEX, DEFAULT 'uploaded' | Estado: uploaded, processing, processed, failed |
| `duration_seconds` | Integer | NULL | Duración del video en segundos |
| `file_size_mb` | Float | NULL | Tamaño del archivo en MB |
| `processed_at` | DateTime | NULL | Timestamp de finalización de procesamiento |
| `correlation_id` | String(100) | NULL, INDEX | ID de correlación para trazabilidad |
| `created_at` | DateTime | NOT NULL, DEFAULT now() | Timestamp de creación |
| `updated_at` | DateTime | NOT NULL, DEFAULT now() | Timestamp de última actualización |

**Estados posibles (VideoStatus Enum):**
- `uploaded` - Recién subido, esperando procesamiento
- `processing` - En proceso de edición por el worker
- `processed` - Listo para votación pública
- `failed` - Error en el procesamiento

**Relaciones:**
- `votes` → 1:N con tabla `votes` (CASCADE DELETE)

**Índices:**
- PRIMARY KEY en `id`
- INDEX en `user_id`
- INDEX en `status` (para filtrar videos procesados)
- INDEX en `correlation_id` (para trazabilidad)

**Notas de Diseño:**
- Campos de jugador desnormalizados del JWT para evitar join con base de datos de autenticación
- Rutas de archivos relativas a `./core/storage`
- `correlation_id` usado para trazar requests a través del sistema asíncrono

---

### Tabla: votes

**Descripción:** Registra votos de usuarios por videos. Implementa regla de negocio: un usuario solo puede votar una vez por video.

**Columnas:**

| Campo | Tipo | Constraints | Descripción |
|-------|------|-------------|-------------|
| `id` | UUID | PRIMARY KEY | ID único del voto (UUID v4) |
| `user_id` | String(64) | NOT NULL, INDEX | ID del usuario que vota |
| `video_id` | UUID | FOREIGN KEY (videos.id), NOT NULL | ID del video votado |
| `created_at` | DateTime | NOT NULL, DEFAULT now() | Timestamp del voto |
| `updated_at` | DateTime | NOT NULL, DEFAULT now() | Timestamp de actualización |

**Relaciones:**
- `video` → N:1 con tabla `videos`

**Foreign Keys:**
- `video_id` REFERENCES `videos(id)` ON DELETE CASCADE

**Constraints:**
- UNIQUE CONSTRAINT `unique_user_video_vote` en (`user_id`, `video_id`)

**Índices:**
- PRIMARY KEY en `id`
- INDEX `idx_vote_user` en `user_id`
- INDEX `idx_vote_video` en `video_id`

**Reglas de Negocio:**
- Un usuario NO puede votar más de una vez por el mismo video (constraint único)
- Si se elimina un video, se eliminan todos sus votos (CASCADE DELETE)

---

## Campos Comunes (Base Models)

### BaseModel (Core DB)

Todas las entidades de la base de datos principal heredan de `BaseModel`:

```python
class BaseModel(Base):
    id = Column(UUID, primary_key=True, default=generate_uuid)
    created_at = Column(DateTime, default=datetime.utcnow, nullable=False)
    updated_at = Column(DateTime, default=datetime.utcnow, onupdate=datetime.utcnow)
```

**Campos automáticos:**
- `id` - UUID v4 generado automáticamente
- `created_at` - Timestamp de creación
- `updated_at` - Timestamp de última modificación (actualizado automáticamente)

### Base (Auth DB)

Las entidades de autenticación usan IDs autoincrementables (Integer) en lugar de UUIDs.

---

## Relaciones Entre Bases de Datos

**IMPORTANTE:** Las dos bases de datos NO tienen foreign keys entre sí por diseño (Database per Service pattern).

**Relación lógica (no física):**
- `videos.user_id` (String) → `users.id` (Integer convertido a String en JWT)
- `votes.user_id` (String) → `users.id` (Integer convertido a String en JWT)

**Motivo:** Separación de servicios. La API Core no accede directamente a la base de datos de autenticación. La información del usuario se obtiene del JWT decodificado.

---

## Desnormalización de Datos

### Campos de Jugador en Videos

Los campos `player_first_name`, `player_last_name` y `player_city` están desnormalizados en la tabla `videos`.

**Razón:**
- Evitar joins entre bases de datos separadas
- Mejorar performance de queries públicas (rankings por ciudad)
- Reducir dependencia del servicio de autenticación

**Fuente de Datos:** JWT token del usuario (claims `first_name`, `last_name`, `city`)

**Actualización:** Al momento de crear el video (upload)

---

## Índices y Optimizaciones

### Índices para Queries Frecuentes

**Rankings por Votos:**
```sql
SELECT v.id, v.title, v.player_city, COUNT(vo.id) as vote_count
FROM videos v
LEFT JOIN votes vo ON v.id = vo.video_id
WHERE v.status = 'processed'
GROUP BY v.id
ORDER BY vote_count DESC;
```
- INDEX en `videos.status`
- INDEX en `votes.video_id`

**Videos de un Usuario:**
```sql
SELECT * FROM videos WHERE user_id = '123' ORDER BY created_at DESC;
```
- INDEX en `videos.user_id`

**Verificar si Usuario ya Votó:**
```sql
SELECT COUNT(*) FROM votes WHERE user_id = '123' AND video_id = 'uuid';
```
- UNIQUE CONSTRAINT en (`user_id`, `video_id`)
- INDEX en `votes.user_id`

---

## Migraciones

Las migraciones de base de datos se manejan con **Alembic** (implícito en FastAPI + SQLAlchemy).

**Ubicación:**
- Core: `core/alembic/` (si existe)
- Auth: `auth_service/alembic/` (si existe)

**Comando para generar migración:**
```bash
alembic revision --autogenerate -m "descripción"
```

**Aplicar migraciones:**
```bash
alembic upgrade head
```

---

## Archivos de Código

**Modelos de Core:**
- [core/app/models/base.py](https://github.com/danrulloa/misw4204-2025-15-desarrollo-de-sw-en-la-nube/blob/main/core/app/models/base.py) - BaseModel
- [core/app/models/video.py](https://github.com/danrulloa/misw4204-2025-15-desarrollo-de-sw-en-la-nube/blob/main/core/app/models/video.py) - Video model
- [core/app/models/vote.py](https://github.com/danrulloa/misw4204-2025-15-desarrollo-de-sw-en-la-nube/blob/main/core/app/models/vote.py) - Vote model

**Modelos de Auth:**
- [auth_service/app/db/models/user.py](https://github.com/danrulloa/misw4204-2025-15-desarrollo-de-sw-en-la-nube/blob/main/auth_service/app/db/models/user.py) - User model
- [auth_service/app/db/models/session.py](https://github.com/danrulloa/misw4204-2025-15-desarrollo-de-sw-en-la-nube/blob/main/auth_service/app/db/models/session.py) - Session model
- [auth_service/app/db/models/refreshToken.py](https://github.com/danrulloa/misw4204-2025-15-desarrollo-de-sw-en-la-nube/blob/main/auth_service/app/db/models/refreshToken.py) - RefreshToken model
```