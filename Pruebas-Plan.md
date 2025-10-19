# Plan de Pruebas de Carga

Análisis de capacidad del sistema ANB Rising Stars Showcase mediante pruebas de carga con k6.

---

## Resumen Ejecutivo

Este documento describe el plan de pruebas de carga diseñado para evaluar el comportamiento y desempeño de la aplicación bajo distintos niveles de concurrencia y volumen de solicitudes. El análisis incluye:

- **Herramienta:** k6 (Grafana k6)
- **Escenarios:** 3 pruebas de carga (sanidad, escalamiento, sostenida)
- **Componentes evaluados:** API Core (upload de videos), Worker (procesamiento), RabbitMQ, PostgreSQL
- **Métricas:** Latencia, throughput, tasa de errores, utilización de recursos
- **Observabilidad:** Grafana + Prometheus + Loki

---

## Objetivos

### Objetivo General

Determinar la capacidad máxima que puede soportar el sistema ANB Rising Stars Showcase bajo diferentes escenarios de carga, identificando cuellos de botella y proponiendo mejoras en la escalabilidad y estabilidad.

### Objetivos Específicos

1. **Validar funcionalidad bajo carga:** Verificar que el sistema funcione correctamente con múltiples usuarios concurrentes
2. **Medir latencia:** Evaluar tiempos de respuesta (p50, p95, p99) en diferentes niveles de carga
3. **Determinar throughput máximo:** Identificar el número máximo de requests por segundo (RPS) que el sistema puede manejar
4. **Identificar cuellos de botella:** Detectar componentes que limitan la capacidad del sistema
5. **Evaluar estabilidad:** Verificar comportamiento del sistema bajo carga sostenida
6. **Analizar consumo de recursos:** Medir utilización de CPU, memoria, red y disco
7. **Validar procesamiento asíncrono:** Verificar que el worker procese videos correctamente bajo carga

---

## Infraestructura de Pruebas

### Ambiente de Pruebas

**Sistema Operativo:** Windows 11
**Docker Desktop:** 4.x
**Recursos asignados a Docker:**
- CPU: 8 cores
- RAM: 8 GB
- Disco: 50 GB

### Arquitectura del Sistema bajo Prueba

**Servicios Evaluados:**
- **anb_api** (FastAPI) - API Core que recibe uploads
- **worker** (Celery + FFmpeg) - Procesamiento asíncrono
- **rabbitmq** (RabbitMQ 3.10) - Message broker
- **anb-core-db** (PostgreSQL 15) - Base de datos principal
- **nginx** (Nginx 1.25) - Reverse proxy

**Stack de Observabilidad:**
- Grafana (dashboards)
- Prometheus (métricas)
- Loki (logs)
- Exportadores: nginx-exporter, pg-exporter, cAdvisor

---

## Herramienta de Pruebas: k6

### ¿Por qué k6?

- **Performance:** Escrito en Go, altamente eficiente
- **Scripting:** JavaScript ES6 para definir escenarios
- **Métricas:** Métricas detalladas out-of-the-box (latencia, throughput, errores)
- **Integración:** Exporta métricas a Prometheus/Grafana
- **Open Source:** Gratuito y ampliamente usado

### Instalación de k6

**Windows:**
```bash
# Con Chocolatey
choco install k6

# O descargar desde https://k6.io/docs/getting-started/installation/
```

**macOS:**
```bash
brew install k6
```

**Linux:**
```bash
sudo gpg -k
sudo gpg --no-default-keyring --keyring /usr/share/keyrings/k6-archive-keyring.gpg --keyserver hkp://keyserver.ubuntu.com:80 --recv-keys C5AD17C747E3415A3642D57D77C6C491D6AC1D69
echo "deb [signed-by=/usr/share/keyrings/k6-archive-keyring.gpg] https://dl.k6.io/deb stable main" | sudo tee /etc/apt/sources.list.d/k6.list
sudo apt-get update
sudo apt-get install k6
```

**Verificar instalación:**
```bash
k6 version
```

---

## Escenarios de Prueba

### Escenario 1: Prueba de Sanidad (Smoke Test)

**Archivo:** `K6/1sanidad.js`

**Objetivo:** Verificar que el sistema funciona correctamente con carga mínima

**Configuración:**
- **Duración:** 1 minuto
- **Usuarios virtuales (VUs):** 5
- **Operación:** Upload de video (POST /api/videos/upload)

**Comando:**
```bash
k6 run K6/1sanidad.js \
  -e BASE_URL=http://localhost:8080 \
  -e FILE_PATH=K6/testVideo.mp4 \
  -e ACCESS_TOKEN=<your-token>
```

**Criterios de Éxito:**
- ✅ Tasa de errores < 1%
- ✅ Latencia p95 < 2s (upload)
- ✅ Todas las solicitudes completan sin timeout

---

### Escenario 2: Prueba de Escalamiento (Ramp-up Test)

**Archivo:** `K6/2escalamiento.js`

**Objetivo:** Evaluar comportamiento del sistema al incrementar usuarios gradualmente

**Configuración:**
- **Fase 1:** 3 minutos de ramp-up hasta 100 VUs
- **Fase 2:** 5 minutos sostenidos con 100 VUs
- **Duración Total:** 8 minutos
- **Operación:** Upload de video

**Comando:**
```bash
k6 run K6/2escalamiento.js \
  -e BASE_URL=http://localhost:8080 \
  -e FILE_PATH=K6/testVideo.mp4 \
  -e ACCESS_TOKEN=<your-token>
```

**Criterios de Éxito:**
- ✅ Sistema escala correctamente hasta 100 VUs
- ✅ Latencia p95 < 5s con 100 VUs
- ✅ Tasa de errores < 5%
- ✅ Sin degradación significativa en fase sostenida

**Variantes:**
- Probar con 200 VUs (modificar `target: 200` en el script)
- Probar con 300 VUs (modificar `target: 300` en el script)

---

### Escenario 3: Prueba Sostenida Corta (Sustained Load)

**Archivo:** `K6/3sostenidaCorta.js`

**Objetivo:** Evaluar estabilidad del sistema bajo carga constante

**Configuración:**
- **Fase 1:** 20 segundos de ramp-up hasta 100 VUs
- **Fase 2:** 5 minutos sostenidos con 100 VUs
- **Duración Total:** 5 minutos 20 segundos
- **Operación:** Upload de video

**Comando:**
```bash
k6 run K6/3sostenidaCorta.js \
  -e BASE_URL=http://localhost:8080 \
  -e FILE_PATH=K6/testVideo.mp4 \
  -e ACCESS_TOKEN=<your-token>
```

**Criterios de Éxito:**
- ✅ Sistema mantiene performance estable durante 5 minutos
- ✅ No hay memory leaks (uso de memoria estable)
- ✅ Latencia p95 no aumenta con el tiempo
- ✅ Tasa de errores < 5%

---

## Métricas Evaluadas

### Métricas de k6

**Latencia:**
- `http_req_duration` - Tiempo total de request
  - `p50` (mediana)
  - `p95` (percentil 95)
  - `p99` (percentil 99)
  - `avg` (promedio)
  - `max` (máximo)

**Throughput:**
- `http_reqs` - Total de requests
- `http_req_rate` - Requests por segundo (RPS)
- `iteration_duration` - Tiempo por iteración completa

**Errores:**
- `http_req_failed` - Porcentaje de requests fallidos
- `checks` - Porcentaje de checks exitosos

**Transferencia de Datos:**
- `data_received` - Datos recibidos
- `data_sent` - Datos enviados

### Métricas del Sistema (Prometheus)

**API Core (anb_api):**
- CPU usage (%)
- Memory usage (MB)
- Requests in-flight (concurrencia)
- Request duration histogram

**Worker:**
- Celery active tasks
- Celery tasks completed/failed
- CPU usage (%)
- Memory usage (MB)

**RabbitMQ:**
- Messages published
- Messages delivered
- Messages in queue
- Consumer utilization

**PostgreSQL (anb-core-db):**
- Connections active
- Transactions per second
- Cache hit ratio
- Queries duration

**Nginx:**
- Requests per second
- Active connections
- Upstream response time

**Contenedores (cAdvisor):**
- CPU usage por contenedor
- Memory usage por contenedor
- Network I/O
- Disk I/O

---

## Procedimiento de Ejecución

### Paso 1: Preparar el Ambiente

1. **Levantar el sistema completo:**
   ```bash
   docker compose up -d
   ```

2. **Verificar que todos los servicios estén healthy:**
   ```bash
   docker compose ps
   ```

3. **Obtener un token JWT válido:**
   ```bash
   # Registrar un usuario (si no existe)
   curl -X POST http://localhost:8080/auth/api/v1/signup \
     -H "Content-Type: application/json" \
     -d '{
       "email": "loadtest@example.com",
       "password1": "TestPass123!",
       "password2": "TestPass123!",
       "first_name": "Load",
       "last_name": "Test",
       "city": "Bogotá",
       "country": "Colombia"
     }'

   # Login para obtener token
   curl -X POST http://localhost:8080/auth/api/v1/login \
     -H "Content-Type: application/json" \
     -d '{
       "email": "loadtest@example.com",
       "password": "TestPass123!"
     }'
   ```

4. **Copiar el `access_token` de la respuesta**

5. **Verificar archivo de video:**
   ```bash
   # Debe existir K6/testVideo.mp4
   ls K6/testVideo.mp4
   ```

### Paso 2: Ejecutar Prueba de Sanidad

```bash
k6 run K6/1sanidad.js \
  -e BASE_URL=http://localhost:8080 \
  -e FILE_PATH=K6/testVideo.mp4 \
  -e ACCESS_TOKEN=<your-token>
```

**Revisar resultados:**
- ✅ Tasa de éxito ~100%
- ✅ Sin errores de timeout
- ✅ Latencia razonable

### Paso 3: Monitorear en Grafana

1. **Abrir Grafana:** http://localhost:8080/grafana/
2. **Credenciales:** admin / admin
3. **Crear dashboard con métricas de Prometheus**
4. **Activar vista de logs en Loki**

### Paso 4: Ejecutar Prueba de Escalamiento

```bash
k6 run K6/2escalamiento.js \
  -e BASE_URL=http://localhost:8080 \
  -e FILE_PATH=K6/testVideo.mp4 \
  -e ACCESS_TOKEN=<your-token>
```

**Durante la prueba:**
- Monitorear CPU/Memory en Grafana
- Observar colas de RabbitMQ
- Revisar logs en tiempo real (Loki)
- Anotar latencias en diferentes etapas

### Paso 5: Ejecutar Prueba Sostenida

```bash
k6 run K6/3sostenidaCorta.js \
  -e BASE_URL=http://localhost:8080 \
  -e FILE_PATH=K6/testVideo.mp4 \
  -e ACCESS_TOKEN=<your-token>
```

**Durante la prueba:**
- Verificar estabilidad de métricas
- Detectar memory leaks
- Verificar que el worker siga procesando

### Paso 6: Recolectar Resultados

**k6 genera reporte en terminal con:**
- Resumen de latencias (p50, p95, p99)
- Total de requests exitosos/fallidos
- Throughput (RPS)
- Data transferred

**Grafana proporciona:**
- Gráficos de métricas a lo largo del tiempo
- Utilización de recursos por servicio
- Logs de errores

---

## Análisis de Resultados

### Latencia Aceptable

**Targets:**
- Upload de video: p95 < 5s, p99 < 10s
- Endpoints de consulta: p95 < 500ms, p99 < 1s

### Throughput Esperado

**Basado en capacidad del sistema:**
- Upload de videos: 10-50 RPS (depende del tamaño del archivo)
- Consultas (GET): 100-500 RPS

### Tasa de Errores

**Aceptable:**
- Smoke test: < 1%
- Ramp-up/Sustained: < 5%

**Crítico:**
- Tasa de errores > 10% indica problema grave

### Utilización de Recursos

**Saludable:**
- CPU < 80% sostenido
- Memory < 80% del límite
- Disk I/O sin saturación

**Cuello de botella:**
- CPU al 100% sostenido
- Memory swap
- Disk I/O al límite

---

## Identificación de Cuellos de Botella

### Posibles Cuellos de Botella

1. **Nginx (Reverse Proxy)**
   - Worker connections agotados
   - Buffer size insuficiente para uploads grandes

2. **API Core (anb_api)**
   - Conexiones a BD agotadas (pool size)
   - CPU alto por validación de requests
   - Timeout de Celery broker

3. **RabbitMQ**
   - Colas saturadas (mensajes acumulados)
   - Memory limit alcanzado
   - Disk space para persistencia

4. **Worker**
   - FFmpeg consume mucha CPU
   - Procesamiento más lento que rate de uploads
   - Memory leaks en tareas largas

5. **PostgreSQL**
   - Max connections alcanzado
   - Queries lentos (falta de índices)
   - Disk I/O en writes

### Estrategias de Optimización

**Nginx:**
- Aumentar `worker_connections`
- Ajustar `client_max_body_size` y buffers
- Habilitar HTTP/2

**API Core:**
- Aumentar pool de conexiones a BD
- Optimizar serialización/validación
- Implementar rate limiting

**RabbitMQ:**
- Aumentar límites de memoria
- Configurar flow control
- Monitorear disk space

**Worker:**
- Escalar horizontalmente (más workers)
- Ajustar `prefetch_multiplier`
- Optimizar configuración de FFmpeg

**PostgreSQL:**
- Aumentar `max_connections`
- Crear índices en columnas frecuentes
- Ajustar shared buffers y work_mem

---

## Recursos

**Scripts de k6:**
- [K6/1sanidad.js](https://github.com/danrulloa/misw4204-2025-15-desarrollo-de-sw-en-la-nube/blob/main/K6/1sanidad.js)
- [K6/2escalamiento.js](https://github.com/danrulloa/misw4204-2025-15-desarrollo-de-sw-en-la-nube/blob/main/K6/2escalamiento.js)
- [K6/3sostenidaCorta.js](https://github.com/danrulloa/misw4204-2025-15-desarrollo-de-sw-en-la-nube/blob/main/K6/3sostenidaCorta.js)

**Documentación:**
- [k6 Documentation](https://k6.io/docs/)
- [Observabilidad](Observabilidad) - Stack de monitoreo
- [Arquitectura](Arquitectura-Descripción) - Componentes del sistema

**Resultados Detallados:**
- [Escenario 1: Capa Web](Pruebas-Escenario-1)
- [Escenario 2: Worker](Pruebas-Escenario-2)