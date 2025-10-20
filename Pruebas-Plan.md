# Plan de Pruebas de Carga

Análisis de capacidad del sistema ANB Rising Stars Showcase para determinar la capacidad máxima que pueden soportar los componentes del sistema.

---

## Objetivo

Ejecutar escenarios de prueba que permitan medir la capacidad máxima que pueden soportar algunos componentes del sistema. El resultado se expresa en este documento de análisis de capacidad con el que se simula el acceso, la carga, el estrés y la utilización de la aplicación.

---

## Lugar y Formato de Entrega

**Documentación Detallada (Wiki):**
- Esta página - Plan de pruebas detallado
- Pruebas-Escenario-1 - Resultados de Capa Web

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

---

## Análisis de Resultados

> En esta sección se documenta y analiza la salida de las tres pruebas principales: Sanidad, Escalamiento Rápido y Sostenida Corta. Para cada prueba se incluye un resumen del comportamiento observados en k6 y en los paneles de Grafana, conclusiones y recomendaciones. Debajo de cada bloque hay espacio reservado para la imagen correspondiente.

### 1) Sanidad (Smoke Test)
<img width="5119" height="2082" alt="sanidad" src="https://github.com/user-attachments/assets/eefef2e4-c6d0-4429-ad5d-183f67301bd4" />


- Resumen de ejecución:
  - Configuración: 5 VUs durante 1 minuto.
  - k6: Todos los checks pasaron (100%), p95 = 786 ms (medido por k6).
  - Grafana: Telemetría registrada correctamente, métricas del endpoint `/videos/upload` visibles.
- Análisis:
  - La prueba de sanidad confirma que el flujo de subida funciona correctamente en condiciones de baja concurrencia.
  - El p95 de 786 ms está por debajo del SLO más estricto (1s), por lo que se considera aceptable.
  - No se observan errores 4xx/5xx ni timeouts.
- Conclusión:
  - Sanidad claramente cumple con el objetivo; el sistema está operativo y las métricas se recogen correctamente.


---

### 2) Escalamiento Rápido (Ramp)
<img width="5119" height="2083" alt="escalamiento" src="https://github.com/user-attachments/assets/71ecefe3-2257-44d5-8117-14b3afec33f0" />


- Resumen de ejecución:
  - Configuración: ramp-up a X VUs (ver script) y mantenimiento.
  - k6: Se observó aumento en latencias; p95 crece por encima de 1s cuando se intenta superar 5 VUs en este entorno.
  - Grafana: Panel de latencia muestra aumento sostenido del p95 hasta valores superiores (observado ~1.5–2.5s según ventana).
- Análisis:
  - En este entorno (máquina local con Docker Desktop y recursos limitados) la API comienza a degradarse cuando se incrementan los VUs más allá de ~5 concurrentes.
  - Aunque el throughput sube, el p95 crece y supera el umbral estricto de 1s, indicando que la API no mantiene el SLO bajo esa carga.
  - Probablemente los factores limitantes son CPU, I/O de disco (escritura temporal de uploads) o configuración de Nginx/proxy buffering. Revisar uso de CPU y disco en Task Manager durante la prueba para identificar cuello de botella.
- Conclusión:
  - Solo soportamos 5 VUs sin degradación significativa en latencia en este entorno. Por encima de ese nivel la latencia p95 ya supera 1s.
- Recomendaciones:
  - Investigar y optimizar:
    - Nginx: streaming y proxy buffering para evitar grandes buffers en memoria.
    - Worker y almacenamiento: confirmar si el sistema backend (almacenamiento o worker) se convierte en cuello de botella.
    - Aumentar recursos (CPU/RAM) o ejecutar la prueba en infraestructura con más capacidad para evaluar un techo real.


---

### 3) Sostenida Corta
<img width="5119" height="2083" alt="sostenido" src="https://github.com/user-attachments/assets/5e00ee5d-6436-4d54-97d4-371a0b11a4ed" />


- Resumen de ejecución:
  - Configuración: 5 minutos al 80% del nivel aceptable (ej. 80 VUs si 100 era el límite teórico — en nuestro caso ajustar a 5 VUs por la degradación observada).
  - k6: No se registran errores significativos, p95 se mantiene degradado respecto a sanidad (pero sin incremento de errores).
  - Grafana: p95 estabiliza en valores por encima de la línea ideal, sin picos masivos de errores.
- Análisis:
  - La prueba sostenida confirma que, aunque la latencia p95 está degradada comparada con sanidad, el servicio no entra en fallo ni retorna errores 5xx.
  - Esto indica que el sistema sufre en latencia pero mantiene disponibilidad funcional.
- Conclusión:
  - Igual que en Escalamiento, hay degradación en latencia pero sin errores. El sistema puede sostener la carga a costa de mayor latencia.
- Recomendaciones:
  - Si el SLO es p95 ≤ 1s, entonces este entorno no cumple; si el SLO tolera p95 ≤ 5s, la carga es aceptable.
  - Priorizar mitigaciones: optimización de uploads streaming, tuning de proxy, evaluar subida directa a almacenamiento si procede.

---

## Métricas y Análisis Numérico (ejemplos)
- Para cada prueba se debe recopilar:
  - Conteo total de requests (`http_reqs`)
  - RPS promedio
  - `http_req_duration` percentiles p50, p95, p99
  - Porcentaje de fallos (`http_req_failed`)
  - Uso de CPU y Memoria del contenedor `anb_api`
  - I/O y uso de disco del host (Task Manager o herramientas de monitoreo)
- Ejemplo rápido (sanidad):
  - Requests totales: 1629
  - p95 (k6): 786 ms
  - Errores: 0%

---

## Documentación de Resultados

- Todos los resultados se documentarán en la Wiki del repo en la sección correspondiente.
- Para cada ejecución incluir:
  - Comando exacto ejecutado
  - Output del k6 (resumen y raw si es necesario)
  - Captura del panel de Grafana con la consulta usada (PromQL)
  - Observaciones y la versión de la imagen/commit utilizada

---

## Conclusiones Generales

- En el entorno local con Docker Desktop la API de uploads mantiene comportamiento correcto a baja concurrencia (5 VUs) con p95 < 1s.
- Al aumentar la carga se observa degradación de la latencia, y el sistema comienza a romper el SLO de 1s muy pronto (en estas pruebas alrededor de >5 VUs).
- No se observaron errores 5xx durante las pruebas, por lo que la degradación es de latencia y no de disponibilidad.
- Recomendaciones principales:
  - Afinar Nginx y la política de buffering para streaming de uploads.
  - Evaluar subida directa a un almacenamiento externo para reducir carga del API (streaming o pre-signed URLs).
  - Repetir pruebas en un entorno con más recursos para conocer el techo real fuera de Docker Desktop.

