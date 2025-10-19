# Arquitectura - Flujo de Proceso

Descripción detallada de los flujos de proceso end-to-end del sistema ANB Rising Stars Showcase, mostrando las interacciones entre componentes desde la perspectiva del usuario.

---

## Diagramas de Flujo

### Flujo de Autenticación

<img width="464" height="555" alt="auth" src="https://github.com/user-attachments/assets/148e11d8-14ed-41b8-bc81-428ee587ad3a" />

**Descripción:** Flujo completo del proceso de autenticación desde el cliente hasta la generación del token JWT.

**Actores:**
- Cliente (navegador/app)
- NGINX Gateway
- Auth Service (aislado)

**Pasos:**
1. Cliente envía credenciales vía `POST /auth/api/v1/login`
2. NGINX enruta la petición al Auth Service
3. Auth Service valida credenciales contra la base de datos
4. Auth Service actualiza la tabla de sesiones
5. Auth Service genera y emite JWT (access + refresh tokens)
6. Cliente recibe JWT para usar en requests subsecuentes

---

### Flujo de Procesamiento de Video

<img width="608" height="1189" alt="core" src="https://github.com/user-attachments/assets/e1435a73-939b-48d5-ae6f-fd8fce58fee4" />

**Descripción:** Flujo completo del procesamiento de video, desde el upload hasta la disponibilidad del video procesado.

**Actores:**
- Cliente
- NGINX Gateway
- Core API (FastAPI)
- RabbitMQ
- Celery Workers
- PostgreSQL Core

---

## Flujo 1: Upload de Video (Detallado)

### Fase 1: Upload Inicial

**Paso 1: Cliente envía video**
```
POST /api/videos/upload
Headers:
  Authorization: Bearer <token>
Body (multipart/form-data):
  video_file: archivo.mp4
  title: "Mi mejor jugada"
```

**Paso 2: NGINX Gateway**
- Recibe el request en puerto 8080
- Valida tamaño del body (max 100MB)
- Aplica timeout de 600s
- Enruta a `/api/*` → `anb_api:8000`

**Paso 3: Core API - Validación JWT**
- AuthMiddleware intercepta el request
- Extrae JWT del header `Authorization`
- Valida JWT localmente (sin llamar a Auth Service)
  - Si válido → continúa
  - Si inválido/expirado → responde 401/403

**Paso 4: Core API - Validación de Request**
- Valida metadatos del video
- Verifica formato de archivo
- Valida tamaño
- Si hay error → responde 400

**Paso 5: Core API - Guardado en Base de Datos**
- Crea registro en tabla `videos`
  - `user_id`: extraído del JWT
  - `title`: del request
  - `status`: "uploaded"
  - `original_path`: ruta del archivo
  - `uploaded_at`: timestamp
- Guarda archivo en `/app/storage/original/{video_id}.mp4`

**Paso 6: Core API - Publicación en RabbitMQ**
- Crea mensaje con `job_id` y metadatos del video
- Publica en exchange `video` con routing key `video.process`
- Mensaje llega a queue `video_tasks`

**Paso 7: Core API - Respuesta al Cliente**
```json
HTTP 202 Accepted
{
  "message": "Video subido correctamente. Procesamiento en curso.",
  "job_id": "123456"
}
```

---

### Fase 2: Procesamiento Asíncrono

**Paso 8: Worker consume mensaje**
- Celery Worker escucha cola `video_tasks`
- Consume mensaje con `job_id`
- Inicia tarea `process_video`

**Paso 9: Worker - Procesamiento con FFmpeg**

**Transformaciones aplicadas:**

1. **Recorte de duración** (máx 30 segundos)
   ```bash
   ffmpeg -i input.mp4 -t 30 temp_cut.mp4
   ```

2. **Normalización a 720p (16:9)**
   ```bash
   ffmpeg -i temp_cut.mp4 -vf scale=1280:720,setsar=1:1 -aspect 16:9 temp_scaled.mp4
   ```

3. **Eliminación de audio**
   ```bash
   ffmpeg -i temp_scaled.mp4 -an temp_no_audio.mp4
   ```

4. **Aplicación de marca de agua**
   ```bash
   ffmpeg -i temp_no_audio.mp4 -i anb_logo.png \
     -filter_complex "overlay=W-w-10:H-h-10" temp_watermark.mp4
   ```

5. **Concatenación con cortinillas**
   ```bash
   # Crear lista de archivos
   echo "file 'intro.mp4'" > concat_list.txt
   echo "file 'temp_watermark.mp4'" >> concat_list.txt
   echo "file 'outro.mp4'" >> concat_list.txt

   # Concatenar
   ffmpeg -f concat -safe 0 -i concat_list.txt -c copy processed.mp4
   ```

**Paso 10: Worker - Subida a Storage**
- Guarda video procesado en `/app/storage/processed/{video_id}.mp4`
- (Futuro: Subir a MinIO/S3)

**Paso 11: Worker - Actualización de Estado**
- Actualiza registro en PostgreSQL Core:
  - `status`: "processed"
  - `processed_path`: ruta del video procesado
  - `processed_at`: timestamp
  - `processed_url`: URL de acceso

**Paso 12: Worker - Finalización**
- Si éxito: ACK del mensaje en RabbitMQ
- Si error: NACK → mensaje va a retry queue o DLQ

---

### Fase 3: Consulta de Resultado

**Paso 13: Cliente consulta estado**
```
GET /api/jobs/{job_id}
Headers:
  Authorization: Bearer <token>
```

**Paso 14: Core API - Respuesta**

Si todavía está en procesamiento:
```json
HTTP 200 OK
{
  "job_id": "123456",
  "status": "uploaded",
  "message": "Seguir consultando"
}
```

Si ya fue procesado:
```json
HTTP 200 OK
{
  "video_id": "a1b2c3d4",
  "title": "Mi mejor jugada",
  "status": "processed",
  "uploaded_at": "2025-03-15T14:22:00Z",
  "processed_at": "2025-03-15T15:10:00Z",
  "original_url": "http://localhost:8080/storage/original/a1b2c3d4.mp4",
  "processed_url": "http://localhost:8080/storage/processed/a1b2c3d4.mp4",
  "votes": 0
}
```

---

## Flujo 2: Votación por Video

**Paso 1: Cliente lista videos públicos**
```
GET /api/public/videos
```

**Respuesta:**
```json
[
  {
    "video_id": "abc123",
    "title": "Triple en movimiento",
    "player": "Juan Pérez",
    "city": "Bogotá",
    "votes": 125,
    "processed_url": "..."
  }
]
```

**Paso 2: Cliente emite voto**
```
POST /api/public/videos/abc123/vote
Headers:
  Authorization: Bearer <token>
```

**Paso 3: Core API - Validaciones**
- Valida JWT
- Verifica que el usuario no haya votado previamente
  - Query: `SELECT * FROM votes WHERE user_id = ? AND video_id = ?`
- Si ya votó → responde 400 "Ya has votado por este video"

**Paso 4: Core API - Registro de Voto**
- Inserta registro en tabla `votes`:
  - `user_id`: del JWT
  - `video_id`: del path param
  - `voted_at`: timestamp

**Paso 5: Core API - Respuesta**
```json
HTTP 200 OK
{
  "message": "Voto registrado exitosamente."
}
```

---

## Flujo 3: Consulta de Rankings

**Paso 1: Cliente solicita ranking**
```
GET /api/public/rankings?city=Bogotá
```

**Paso 2: Core API - Consulta a Base de Datos**

**Query (simplificada):**
```sql
SELECT
  u.username,
  u.city,
  COUNT(vt.id) as votes
FROM users u
JOIN videos v ON v.user_id = u.id
LEFT JOIN votes vt ON vt.video_id = v.id
WHERE u.city = 'Bogotá' AND v.status = 'processed'
GROUP BY u.id, u.username, u.city
ORDER BY votes DESC
LIMIT 50;
```

**Optimización con Caché (recomendado):**
- Implementar Redis con TTL de 1-5 minutos
- Key: `ranking:city:{city_name}`
- Reduce carga en PostgreSQL

**Paso 3: Core API - Respuesta**
```json
[
  {
    "position": 1,
    "username": "superplayer",
    "city": "Bogotá",
    "votes": 1530
  },
  {
    "position": 2,
    "username": "nextstar",
    "city": "Bogotá",
    "votes": 1495
  }
]
```

---

## Flujo 4: Manejo de Errores en Procesamiento

### Escenario: Error al Procesar Video

**Paso 1: Worker encuentra error**
- FFmpeg falla (archivo corrupto, formato no soportado, etc.)
- Worker captura excepción

**Paso 2: Worker - Lógica de Reintentos**
- Verifica número de intentos (max_retries = 3)
- Si intentos < max_retries:
  - Incrementa contador
  - Calcula backoff exponencial: `delay = 2^(attempt) * 60s`
  - Publica mensaje a `video_retry_60s` queue
- Si intentos >= max_retries:
  - Marca video como "failed" en BD
  - Envía mensaje a Dead Letter Queue (`video_dlq`)

**Paso 3: Monitoreo**
- Mensaje en DLQ genera alerta en Grafana
- Equipo de ops revisa logs en Loki
- Se toma acción correctiva

**Paso 4: Cliente consulta estado**
```json
{
  "status": "failed",
  "error": "El formato del video no es compatible"
}
```

---

## Flujo 5: Observabilidad y Monitoreo

### Recolección de Métricas

**Paso 1: Servicios exponen métricas**
- Core API: `GET /metrics` (Prometheus format)
- RabbitMQ: Puerto 15692
- PostgreSQL: pg_exporter:9187
- Nginx: nginx_status via nginx-exporter:9113
- Contenedores: cAdvisor:8080

**Paso 2: Prometheus scraping**
- Cada 15 segundos Prometheus hace scrape
- Almacena time-series data
- Evalúa alertas (futuro)

**Paso 3: Visualización en Grafana**
- Dashboards configurados
- Queries PromQL
- Alertas visuales

### Recolección de Logs

**Paso 1: Contenedores emiten logs**
- Stdout/stderr de todos los contenedores
- Formato: JSON estructurado (recomendado)

**Paso 2: Promtail recolecta logs**
- Lee `/var/lib/docker/containers`
- Aplica labels:
  - `container_name`
  - `compose_service`
- Envía a Loki

**Paso 3: Almacenamiento en Loki**
- Indexa por labels
- Comprime y almacena

**Paso 4: Consulta en Grafana**
- LogQL queries
- Filtrado por servicio, nivel, etc.
- Correlación con métricas

---

## Tiempos Esperados (SLA indicativo)

| Operación | Tiempo Esperado | Timeout |
|-----------|-----------------|---------|
| Login | < 200ms | 5s |
| Upload de video (100MB) | < 30s | 600s |
| Procesamiento de video | 30s - 2min | - |
| Consulta de videos | < 100ms | 5s |
| Votación | < 150ms | 5s |
| Consulta de rankings | < 300ms (sin caché) / < 50ms (con caché) | 5s |

---

## Consideraciones de Escalabilidad

### Bottlenecks Identificados

1. **Procesamiento de Videos**
   - Solución: Escalar workers horizontalmente
   - `docker compose up -d --scale worker=5`

2. **Consulta de Rankings**
   - Solución: Implementar Redis cache
   - TTL: 1-5 minutos

3. **Uploads concurrentes**
   - Solución: Connection pooling en PostgreSQL
   - Nginx upstream con múltiples instancias de API

4. **Storage de videos**
   - Solución actual: Filesystem local compartido
   - Futuro: MinIO/S3 con CDN

---

## Referencias

- [compose.yaml](https://github.com/danrulloa/misw4204-2025-15-desarrollo-de-sw-en-la-nube/blob/main/compose.yaml) - Configuración de infraestructura
- [Modelo de Despliegue](Arquitectura-Modelo-de-Despliegue) - Vista de deployment
- [Diagrama de Componentes](Arquitectura-Diagrama-de-Componentes) - Vista de componentes
- [API Documentation](Arquitectura-API-Documentation) - Especificación de endpoints