# Modelo de Datos

Esta página describe el modelo de datos del sistema ANB Rising Stars Showcase. El modelo de datos es consistente a lo largo de las tres entregas, aunque la infraestructura de bases de datos evoluciona desde contenedores Docker hasta Amazon RDS.

---

## Descripción General

El sistema utiliza dos bases de datos PostgreSQL separadas para mantener la segregación de responsabilidades: una base de datos para el Core API (`anb_core`) y otra para el Auth Service (`anb_auth`). Esta separación permite escalar y gestionar independientemente los datos de autenticación y los datos del negocio.

---

## Base de Datos: anb_core

La base de datos `anb_core` almacena toda la información relacionada con videos, usuarios, votos y rankings.

### Tabla: users

Almacena información de los jugadores que suben videos.

| Campo | Tipo | Descripción |
|-------|------|-------------|
| id | UUID | Identificador único del usuario |
| name | VARCHAR(255) | Nombre completo del jugador |
| city | VARCHAR(100) | Ciudad de origen |
| country | VARCHAR(100) | País de origen |
| created_at | TIMESTAMP | Fecha de creación del registro |

### Tabla: videos

Almacena metadatos de los videos subidos por los usuarios.

| Campo | Tipo | Descripción |
|-------|------|-------------|
| id | UUID | Identificador único del video |
| user_id | UUID | Referencia al usuario propietario (FK) |
| filename | VARCHAR(255) | Nombre del archivo original |
| file_path | VARCHAR(500) | Ruta del archivo (local o S3) |
| processed_path | VARCHAR(500) | Ruta del archivo procesado (local o S3) |
| status | VARCHAR(50) | Estado: UPLOADED, PROCESSING, COMPLETED, FAILED |
| duration | INTEGER | Duración del video en segundos |
| created_at | TIMESTAMP | Fecha de subida |
| updated_at | TIMESTAMP | Fecha de última actualización |

**Estados del video:**
- `UPLOADED`: Video subido, esperando procesamiento
- `PROCESSING`: En proceso de transformación
- `COMPLETED`: Procesamiento completado exitosamente
- `FAILED`: Error en el procesamiento

### Tabla: votes

Almacena los votos del público por los videos.

| Campo | Tipo | Descripción |
|-------|------|-------------|
| id | UUID | Identificador único del voto |
| video_id | UUID | Referencia al video votado (FK) |
| voter_ip | VARCHAR(45) | Dirección IP del votante (para evitar duplicados) |
| created_at | TIMESTAMP | Fecha del voto |

**Restricción:** Un IP solo puede votar una vez por video.

### Tabla: rankings

Almacena los rankings de jugadores por ciudad (calculados dinámicamente).

| Campo | Tipo | Descripción |
|-------|------|-------------|
| id | UUID | Identificador único del ranking |
| user_id | UUID | Referencia al usuario (FK) |
| city | VARCHAR(100) | Ciudad del ranking |
| total_votes | INTEGER | Número total de votos |
| position | INTEGER | Posición en el ranking |
| updated_at | TIMESTAMP | Fecha de última actualización |

---

## Base de Datos: anb_auth

La base de datos `anb_auth` almacena exclusivamente información de autenticación y sesiones.

### Tabla: users

Almacena credenciales y información de autenticación de usuarios.

| Campo | Tipo | Descripción |
|-------|------|-------------|
| id | UUID | Identificador único del usuario |
| username | VARCHAR(100) | Nombre de usuario (único) |
| email | VARCHAR(255) | Correo electrónico (único) |
| password_hash | VARCHAR(255) | Hash de la contraseña (bcrypt) |
| created_at | TIMESTAMP | Fecha de registro |
| last_login | TIMESTAMP | Fecha del último login |

### Tabla: refresh_tokens

Almacena tokens de refresh para renovación de sesiones.

| Campo | Tipo | Descripción |
|-------|------|-------------|
| id | UUID | Identificador único del token |
| user_id | UUID | Referencia al usuario (FK) |
| token | VARCHAR(500) | Token de refresh |
| expires_at | TIMESTAMP | Fecha de expiración |
| created_at | TIMESTAMP | Fecha de emisión |

---

## Relaciones Entre Entidades

### Relación: users (anb_core) ↔ videos

Un usuario puede tener múltiples videos. Relación uno a muchos.

```
users (1) ──── (N) videos
```

### Relación: videos ↔ votes

Un video puede recibir múltiples votos. Relación uno a muchos.

```
videos (1) ──── (N) votes
```

### Relación: users (anb_core) ↔ rankings

Un usuario puede aparecer en múltiples rankings (por ciudad). Relación uno a muchos.

```
users (1) ──── (N) rankings
```

### Relación: users (anb_auth) ↔ refresh_tokens

Un usuario puede tener múltiples tokens de refresh activos. Relación uno a muchos.

```
users (anb_auth) (1) ──── (N) refresh_tokens
```

---

## Diagrama ERD Simplificado

<img width="1000" height="750" alt="Modelo de Datos" src="https://github.com/user-attachments/assets/c50e745b-8615-44cf-a405-315aec5f80f7" />
---

## Consideraciones de Diseño

### Separación de Bases de Datos

La separación entre `anb_core` y `anb_auth` proporciona:
- Seguridad mejorada: Credenciales aisladas del resto de datos
- Escalabilidad independiente: Cada base de datos puede escalar según su carga
- Mantenimiento simplificado: Actualizaciones de esquema independientes

### Normalización

El modelo de datos sigue principios de normalización para evitar redundancia:
- Información de usuario duplicada entre `anb_core.users` y `anb_auth.users` es intencional para mantener separación completa
- Rankings se calculan dinámicamente pero se almacenan en caché para mejorar rendimiento

### Índices

Índices principales:
- `users.username` (único) en `anb_auth`
- `users.email` (único) en `anb_auth`
- `videos.user_id` en `anb_core` para búsquedas por usuario
- `videos.status` en `anb_core` para filtrado por estado
- `votes.video_id` en `anb_core` para conteo de votos
- `votes.voter_ip` en `anb_core` para validación de votos únicos

---

## Migraciones Entre Entregas

### Entrega 1 y 2

El modelo de datos permanece idéntico. La diferencia radica en la infraestructura:
- Entrega 1: PostgreSQL en contenedores Docker
- Entrega 2: PostgreSQL en contenedores Docker en instancias EC2 separadas

### Entrega 3

El modelo de datos sigue siendo el mismo, pero la infraestructura migra a Amazon RDS:
- Dos instancias RDS PostgreSQL separadas (`anb-core-rds` y `anb-auth-rds`)
- Backups automáticos con 7 días de retención
- Almacenamiento auto-escalable (20-100 GB)
- Encriptación en reposo habilitada

---

## Enlaces Relacionados

* [Arquitectura General](Arquitectura-General) - Descripción general del sistema
* [Documentación de API](Arquitectura-API-Documentation) - Endpoints que utilizan estas entidades
* [Entrega 1](Entrega-1) - Implementación con PostgreSQL en contenedores
* [Entrega 3](Entrega-3) - Migración a Amazon RDS

---

**Última actualización:** Noviembre 2025
