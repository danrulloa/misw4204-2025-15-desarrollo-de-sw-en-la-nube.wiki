# Cómo Iniciar

Guía completa para configurar y ejecutar el proyecto ANB Rising Stars Showcase en tu entorno local.

---

## Prerrequisitos

Antes de comenzar, asegúrate de tener instalado:

- **Docker Desktop** (o Docker Engine) versión 20.10 o superior
- **Docker Compose** v2 (incluido en Docker Desktop)
- **Git** para clonar el repositorio
- **Mínimo 4GB de RAM** disponible para los contenedores
- **Espacio en disco:** Al menos 5GB libres

### Verificar instalación

```bash
# Verificar Docker
docker --version

# Verificar Docker Compose
docker compose version

# Verificar Git
git --version
```

---

## Paso 1: Clonar el Repositorio

```bash
git clone https://github.com/danrulloa/misw4204-2025-15-desarrollo-de-sw-en-la-nube.git
cd misw4204-2025-15-desarrollo-de-sw-en-la-nube
```

---

## Paso 2: Levantar los Servicios

### Levantar todos los servicios

```bash
docker compose up -d
```

Este comando levantará automáticamente:
- API Principal (Core)
- Servicio de Autenticación
- Worker de Procesamiento
- RabbitMQ
- PostgreSQL (2 instancias)
- Nginx
- Stack de Observabilidad (Grafana, Prometheus, Loki, Tempo, etc.)

### Verificar que los servicios estén corriendo

```bash
docker compose ps
```

Deberías ver todos los servicios con estado `running` o `healthy`.

### Verificar logs

```bash
# Ver logs de todos los servicios
docker compose logs

# Ver logs de un servicio específico
docker compose logs -f anb_api
docker compose logs -f worker
docker compose logs -f rabbitmq
```

---

## Paso 3: Cargar Datos de Prueba (Opcional)

Para facilitar las pruebas, puedes cargar datos de ejemplo en la base de datos:

```bash
docker compose exec anb_api python seed_data.py
```

Este script crea:
- 5 videos de muestra en diferentes estados (uploaded, processing, processed, failed)
- 21 votos distribuidos entre los videos
- Usuarios de prueba con datos completos

Para más información sobre los datos de prueba, consulta: [core/SEED_DATA.md](https://github.com/danrulloa/misw4204-2025-15-desarrollo-de-sw-en-la-nube/blob/main/core/SEED_DATA.md)

---

## Paso 4: Acceso a Servicios

Una vez que todos los servicios estén corriendo, puedes acceder a:

### Documentación de la API

| Servicio | URL | Descripción |
|----------|-----|-------------|
| Swagger API Principal | http://localhost:8080/api/docs | Documentación interactiva de la API Core |
| ReDoc API Principal | http://localhost:8080/api/redoc | Documentación alternativa de la API Core |
| Swagger Autenticación | http://localhost:8080/auth/docs | Documentación del servicio de autenticación |
| ReDoc Autenticación | http://localhost:8080/auth/redoc | Documentación alternativa de autenticación |

### Herramientas de Monitoreo

| Servicio | URL | Credenciales | Descripción |
|----------|-----|--------------|-------------|
| RabbitMQ Management | http://localhost:15672 | usuario: `rabbit`<br>contraseña: `rabbitpass` | Gestión de colas y mensajes |
| Grafana | http://localhost:8080/grafana/ | usuario: `admin`<br>contraseña: `admin` | Dashboards y visualización |
| Prometheus | http://localhost:9090 | - | Métricas del sistema |
| Jaeger UI (Tempo) | http://localhost:16686 | - | Distributed tracing |

Para más detalles sobre observabilidad, consulta: [Observabilidad](Observabilidad)

### Endpoints de la API

Todos los endpoints están documentados en Swagger UI. Principales rutas:

**Autenticación:**
- `POST /auth/api/v1/signup` - Registro de usuarios
- `POST /auth/api/v1/login` - Inicio de sesión
- `POST /auth/api/v1/refresh` - Refrescar token

**Gestión de Videos (requieren autenticación):**
- `POST /api/videos/upload` - Subir video
- `GET /api/videos` - Listar mis videos
- `GET /api/videos/{id}` - Detalle de video
- `DELETE /api/videos/{id}` - Eliminar video

**Endpoints Públicos:**
- `GET /api/public/videos` - Listar videos públicos
- `GET /api/public/videos/{id}` - Consultar video público
- `POST /api/public/videos/{id}/vote` - Votar por video
- `GET /api/public/rankings` - Ver rankings

Para más información, consulta: [API Documentation](Arquitectura-API-Documentation)

---

## Comandos Útiles

### Detener los servicios

```bash
# Detener servicios (mantiene volúmenes)
docker compose down

# Detener servicios y eliminar volúmenes (borra base de datos)
docker compose down -v
```

### Reiniciar servicios

```bash
# Reiniciar todos los servicios
docker compose restart

# Reiniciar un servicio específico
docker compose restart anb_api
docker compose restart worker
```

### Reconstruir servicios

Si realizas cambios en el código:

```bash
# Reconstruir y reiniciar servicios
docker compose up -d --build

# Forzar reconstrucción completa
docker compose up -d --build --force-recreate
```

### Ver logs en tiempo real

```bash
# Logs de la API principal
docker compose logs -f anb_api

# Logs del servicio de autenticación
docker compose logs -f anb-auth-service

# Logs del worker
docker compose logs -f worker

# Logs de RabbitMQ
docker compose logs -f rabbitmq
```

### Ejecutar comandos dentro de contenedores

```bash
# Shell en el contenedor de la API
docker compose exec anb_api bash

# Shell en el contenedor del worker
docker compose exec worker bash

# Ejecutar script de datos de prueba
docker compose exec anb_api python seed_data.py
```

### Ver estado de los servicios

```bash
# Estado de todos los servicios
docker compose ps

# Estado detallado con recursos
docker stats
```

### Inspeccionar colas de RabbitMQ

```bash
# Ver todas las colas y mensajes
docker compose exec rabbitmq rabbitmqctl list_queues name messages consumers

# Ver exchanges
docker compose exec rabbitmq rabbitmqctl list_exchanges

# Ver bindings
docker compose exec rabbitmq rabbitmqctl list_bindings
```

---

## Troubleshooting

### Los servicios no levantan

**Problema:** `docker compose up` falla o los servicios no inician.

**Soluciones:**

1. Verificar logs detallados:
   ```bash
   docker compose logs
   ```

2. Reconstruir desde cero:
   ```bash
   docker compose down -v
   docker compose up -d --build
   ```

3. Verificar que Docker Desktop esté corriendo

4. Verificar espacio en disco:
   ```bash
   docker system df
   ```

### Puerto 8080 en uso

**Problema:** El puerto 8080 ya está ocupado por otro servicio.

**Solución:** Editar `compose.yaml` y cambiar el puerto de Nginx:

```yaml
nginx:
  ports:
    - "8081:80"  # Cambiar 8080 por otro puerto disponible
```

Luego reiniciar:
```bash
docker compose down
docker compose up -d
```

### Videos no se procesan

**Problema:** Los videos quedan en estado "processing" indefinidamente.

**Diagnóstico:**

1. Verificar que el worker está corriendo:
   ```bash
   docker compose ps worker
   ```

2. Ver logs del worker:
   ```bash
   docker compose logs -f worker
   ```

3. Verificar colas de RabbitMQ en http://localhost:15672
   - Revisar que la cola `video_tasks` tenga consumers
   - Verificar mensajes en `video_dlq` (dead letter queue)

**Soluciones:**

- Reiniciar el worker:
  ```bash
  docker compose restart worker
  ```

- Verificar conectividad con RabbitMQ:
  ```bash
  docker compose logs worker | grep -i rabbit
  ```

### Error de conexión a la base de datos

**Problema:** La API no puede conectarse a PostgreSQL.

**Diagnóstico:**

1. Verificar que las bases de datos estén corriendo:
   ```bash
   docker compose ps anb-auth-db anb-core-db
   ```

2. Ver logs de las bases de datos:
   ```bash
   docker compose logs anb-auth-db
   docker compose logs anb-core-db
   ```

**Solución:**

Reiniciar los servicios de base de datos:
```bash
docker compose restart anb-auth-db anb-core-db
docker compose restart anb_api anb-auth-service
```

### Servicios consumen mucha memoria

**Problema:** Docker consume mucha RAM.

**Soluciones:**

1. Verificar consumo de recursos:
   ```bash
   docker stats
   ```

2. Detener servicios de observabilidad si no los necesitas:
   ```bash
   docker compose stop grafana prometheus loki tempo promtail
   ```

3. Ajustar límites de memoria en `compose.yaml` si es necesario

### RabbitMQ Management no accesible

**Problema:** No puedes acceder a http://localhost:15672

**Diagnóstico:**

1. Verificar que RabbitMQ está corriendo:
   ```bash
   docker compose ps rabbitmq
   ```

2. Verificar que el plugin de management está habilitado:
   ```bash
   docker compose exec rabbitmq rabbitmq-plugins list
   ```

**Solución:**

Reiniciar RabbitMQ:
```bash
docker compose restart rabbitmq
```

### Limpiar todo y empezar de cero

Si experimentas problemas persistentes:

```bash
# Detener y eliminar todo (contenedores, volúmenes, redes)
docker compose down -v

# Limpiar imágenes huérfanas
docker image prune -a

# Limpiar volúmenes huérfanos
docker volume prune

# Levantar de nuevo
docker compose up -d --build
```

---

## Desarrollo Local (sin Docker)

Si necesitas ejecutar servicios individuales para desarrollo local, consulta los READMEs específicos:

- [core/README.md](https://github.com/danrulloa/misw4204-2025-15-desarrollo-de-sw-en-la-nube/blob/main/core/README.md) - API Principal
- [auth_service/README.md](https://github.com/danrulloa/misw4204-2025-15-desarrollo-de-sw-en-la-nube/blob/main/auth_service/README.md) - Servicio de Autenticación
- [worker/README.md](https://github.com/danrulloa/misw4204-2025-15-desarrollo-de-sw-en-la-nube/blob/main/worker/README.md) - Worker de Procesamiento

---

## Próximos Pasos

Una vez que tengas el sistema corriendo:

1. Explora la documentación de la API en Swagger: http://localhost:8080/api/docs
2. Prueba los endpoints con la [Colección Postman](Testing)
3. Revisa los dashboards de [Observabilidad](Observabilidad)
4. Consulta la [Arquitectura](Arquitectura-Descripción) para entender el sistema
```