# Plan de Pruebas de Carga

Análisis de capacidad del sistema ANB Rising Stars Showcase para determinar la capacidad máxima que pueden soportar los componentes del sistema.

---

## Objetivo

Ejecutar escenarios de prueba que permitan medir la capacidad máxima que pueden soportar algunos componentes del sistema. El resultado se expresa en este documento de análisis de capacidad con el que se simula el acceso, la carga, el estrés y la utilización de la aplicación.

---

## Lugar y Formato de Entrega

**Documentación Detallada (Wiki):**
- Esta página - Plan de pruebas detallado
- [Pruebas-Escenario-1](Pruebas-Escenario-1) - Resultados de Capa Web
- [Pruebas-Escenario-2](Pruebas-Escenario-2) - Resultados de Worker

**Scripts de Prueba:**
- Scripts k6 en directorio `/K6/`
- Toda la documentación entregada vía GitHub

---

## Infraestructura para Ejecución de Pruebas

### Ambiente de Pruebas

**Recomendación del curso:** Realizar las pruebas desde el equipo local para evitar bloqueos de AWS Academy.

**Nuestra implementación:**
- **Sistema Operativo:** Windows 11
- **Docker Desktop:** 4.x

### Servicios Evaluados

**Componentes del sistema:**
- **anb_api** (FastAPI) - API Core que recibe uploads

**Stack de Observabilidad:**
- Grafana (dashboards y visualización)
- Prometheus (métricas de todos los servicios)
- Loki (agregación de logs)
- Promtail (recolección de logs)
- Exportadores: nginx-exporter, pg-exporter, cAdvisor

---

## Escenarios de Prueba

El documento "Entrega 1 - Análisis de Capacidad" define dos escenarios principales:

### Escenario 1: Capacidad de la Capa Web (Usuarios Concurrentes)

**Objetivo:** Determinar el número de usuarios concurrentes (y RPS asociado) que la API de subida soporta cumpliendo SLOs, sin estar limitado por la capa asíncrona.

#### Escenarios de Prueba

**1. Sanidad (Smoke Test)**
- **Objetivo:** Validar que todo responde y la telemetría está activa
- **Configuración:** 5 usuarios durante 1 minuto
- **Script:** `K6/1sanidad.js`
- **Comando:**
  ```bash
  k6 run K6/1sanidad.js \
    -e BASE_URL=http://localhost:8080 \
    -e FILE_PATH=K6/testVideo.mp4 \
    -e ACCESS_TOKEN=<your-token>
  ```

**2. Escalamiento Rápido (Ramp)**
- **Objetivo:** Observar degradación al aumentar usuarios
- **Configuración:**
  - Iniciar en 0 y aumentar hasta X usuarios en 3 minutos
  - Mantener 5 minutos
  - Repetir con X creciente: 100 → 200 → 300
- **Script:** `K6/2escalamiento.js`
- **Comando:**
  ```bash
  # Con 100 VUs (editar target en el script para 200 o 300)
  k6 run K6/2escalamiento.js \
    -e BASE_URL=http://localhost:8080 \
    -e FILE_PATH=K6/testVideo.mp4 \
    -e ACCESS_TOKEN=<your-token>
  ```

**3. Sostenida Corta**
- **Objetivo:** Confirmar estabilidad bajo carga constante
- **Configuración:**
  - Ejecutar 5 minutos en el 80% de X (mejor nivel previo sin degradación)
  - Por ejemplo: 80 VUs si 100 fue el máximo sin degradación
- **Script:** `K6/3sostenidaCorta.js` (ajustar VUs según resultados previos)
- **Comando:**
  ```bash
  k6 run K6/3sostenidaCorta.js \
    -e BASE_URL=http://localhost:8080 \
    -e FILE_PATH=K6/testVideo.mp4 \
    -e ACCESS_TOKEN=<your-token>
  ```

#### Criterios de Éxito/Fallo

**Capacidad Máxima** - Mayor número de usuarios concurrentes que cumple:

- ✅ **p95 de endpoints ≤ 1s** (criterio ideal del PDF)
- ⚠️ **p95 de endpoints ≤ 5s** (criterio ajustado considerando procesamiento real)
- ✅ **Errores (4xx evitables/5xx) ≤ 5%**
- ✅ **Sin resets/timeouts anómalos ni throttling del almacenamiento**

**Si se supera capacidad máxima:**
- Registrar el primer KPI que se degrada (CPU del API, ancho de banda, etc.)
- Usarlo como guía de mejora

#### Herramientas

**Generador de carga:**
- **k6** (Grafana k6) - Seleccionado por experiencia previa del equipo

**Justificación de k6:**
- Experiencia previa del equipo con la herramienta
- Scripting sencillo en JavaScript ES6
- Métricas detalladas out-of-the-box (p50, p95, p99)
- Alto rendimiento (escrito en Go)
- Open source y bien documentado

**Observabilidad:**
- Prometheus/Grafana para métricas del sistema
- APM con métricas expuestas por FastAPI
- Loki para logs en tiempo real

## Análisis de Resultados

### Métricas de k6

**Latencia:**
- `http_req_duration` con percentiles (p50, p95, p99, max)
- Desglose: `http_req_sending`, `http_req_waiting`, `http_req_receiving`

**Throughput:**
- `http_reqs` - Total de requests
- Calcular RPS: total_reqs / duración_prueba_segundos

**Errores:**
- `http_req_failed` - Porcentaje de requests fallidos
- `checks` - Porcentaje de validaciones exitosas


## Documentación de Resultados

Los resultados detallados de la ejecución de pruebas se documentan en:

### Escenario 1: Capacidad de la Capa Web

**Página:** [Pruebas-Escenario-1](Pruebas-Escenario-1)

**Contenido:**
- Resultados de pruebas con 100, 200, 300 VUs
- Gráficos de latencia vs usuarios concurrentes
- Curva de throughput (RPS)
- Evidencias de cuellos de botella (screenshots de Grafana)
- Análisis de degradación
- Conclusiones y recomendaciones

### Escenario 2: Rendimiento de la Capa Worker

**Página:** [Pruebas-Escenario-2](Pruebas-Escenario-2)

**Contenido:**
- Tabla de capacidad por configuración (1/2/4 workers × 50/100 MB)
- Gráficos de throughput (videos/min)
- Tiempo medio de servicio
- Análisis de saturación
- Evidencias de cuellos de botella
- Conclusiones y recomendaciones