# Plan de Pruebas de Carga - Explicación

Este documento explica de manera simple qué son las pruebas de carga del proyecto, qué se solicita evaluar, y las diferencias fundamentales entre los dos escenarios de prueba.

---

## ¿Qué son las Pruebas de Carga?

Las pruebas de carga son experimentos diseñados para medir la **capacidad máxima** que puede soportar el sistema antes de degradarse o fallar.

El objetivo es responder preguntas clave como:
- ¿Cuántos usuarios simultáneos puede manejar la aplicación?
- ¿Cuántos videos por minuto puede procesar el sistema?
- ¿Dónde están los cuellos de botella que limitan la capacidad?
- ¿Cómo se comporta el sistema bajo carga sostenida?

---

## ¿Qué se pide evaluar?

El análisis de capacidad debe cubrir **dos escenarios independientes**:

### 1. Escenario 1: Capacidad de la Capa Web (API)
Evaluar la capacidad del API para recibir y procesar requests de usuarios concurrentes.

### 2. Escenario 2: Capacidad del Worker (Procesamiento Asíncrono)
Evaluar la capacidad del worker para procesar videos mediante transcodificación con FFmpeg.

Ambos escenarios son **complementarios** y evalúan **diferentes componentes** del sistema.

---

## Escenario 1: Capacidad de la Capa Web

### ¿Qué evalúa?

Este escenario mide la capacidad del **Core API** para manejar peticiones HTTP concurrentes, específicamente el endpoint de subida de videos.

### ¿Qué componentes involucra?

- Application Load Balancer (ALB)
- Core API (Auto Scaling Group)
- Amazon S3 (almacenamiento)
- Amazon RDS (base de datos)
- RabbitMQ (para encolar tareas de procesamiento)

### ¿Qué se mide?

**Usuarios Virtuales (VUs):** Número de usuarios simultáneos haciendo requests
**Latencia:** Tiempo de respuesta del API (p50, p95, p99)
**Throughput:** Requests por segundo (RPS) y MB/s transferidos
**Tasa de errores:** Porcentaje de requests fallidos (4xx, 5xx)
**Escalado:** Comportamiento del Auto Scaling Group bajo carga

### ¿Qué pruebas se ejecutan?

1. **Prueba de Sanidad:** 5 usuarios durante 1 minuto para validar funcionamiento básico
2. **Prueba de Escalamiento Gradual:** Ramp-up progresivo para observar comportamiento del ASG
3. **Prueba Sostenida:** Carga constante durante 5 minutos para evaluar estabilidad
4. **Prueba de Carga Máxima:** Escalado hasta 50 usuarios durante 20 minutos para identificar capacidad máxima

### ¿Qué herramienta se usa?

**k6 (Grafana k6):** Generador de carga HTTP que simula múltiples usuarios virtuales ejecutando requests concurrentes al endpoint `POST /api/videos/upload`.

### ¿Cuál es el flujo evaluado?

1. Usuario virtual autenticado sube un video de 50 MB
2. El ALB distribuye el request a una instancia del Core API
3. El Core API guarda el video en S3
4. El Core API registra el video en RDS
5. El Core API encola una tarea de procesamiento en RabbitMQ
6. El Core API responde al usuario con status 201

**Nota importante:** Este escenario **NO** incluye el procesamiento del video, solo la subida y encolado.

### Criterios de Éxito

- **Latencia p95** ≤ 5,000 ms para carga moderada
- **Latencia p95** ≤ 10,000 ms para carga máxima
- **Tasa de errores 5xx** < 5%
- **Tasa de éxito** ≥ 95%
- **ASG escala correctamente** cuando CPU > 60%

---

## Escenario 2: Capacidad del Worker

### ¿Qué evalúa?

Este escenario mide la capacidad del **Worker** para procesar videos mediante transcodificación con FFmpeg de forma asíncrona.

### ¿Qué componentes involucra?

- Worker (Celery + FFmpeg)
- RabbitMQ (cola de tareas)
- Amazon S3 (entrada y salida de videos)
- Amazon RDS (actualización de estados)

### ¿Qué se mide?

**Throughput:** Videos procesados por minuto
**Tiempo de procesamiento:** Tiempo promedio por video
**Tasa de éxito:** Porcentaje de videos procesados sin errores
**Uso de recursos:** CPU y memoria del worker
**Estado de cola:** Mensajes pendientes en RabbitMQ

### ¿Qué pruebas se ejecutan?

1. Encolar un lote de videos (por ejemplo, 115 videos) en RabbitMQ
2. Observar el throughput del worker mientras procesa la cola
3. Medir cuántos videos por minuto se procesan
4. Verificar que todos los videos se procesen exitosamente
5. Analizar el uso de CPU y memoria durante el procesamiento

### ¿Qué herramienta se usa?

**Observación manual de métricas:**
- RabbitMQ Management UI (estado de la cola)
- Grafana dashboards (métricas de Celery y worker)
- CloudWatch (CPU y memoria del worker)

No se usa k6 porque el worker opera de forma asíncrona, no responde a requests HTTP directos.

### ¿Cuál es el flujo evaluado?

1. Videos ya están subidos en S3 (desde Escenario 1)
2. Tareas de procesamiento están en cola de RabbitMQ
3. El Worker consume una tarea de la cola
4. El Worker descarga el video original desde S3
5. El Worker ejecuta FFmpeg para transcodificar el video
6. El Worker sube el video procesado a S3
7. El Worker actualiza el estado del video en RDS
8. El Worker marca la tarea como completada en RabbitMQ

### Criterios de Éxito

- **Throughput sostenido medible** (videos/minuto)
- **Cola de RabbitMQ estable** (sin crecimiento indefinido)
- **Tasa de errores** = 0%
- **Uso de recursos** dentro de límites de la instancia

---

## Diferencias Clave entre Escenario 1 y Escenario 2

| Aspecto | Escenario 1 (Capa Web) | Escenario 2 (Worker) |
|---------|------------------------|----------------------|
| **Qué evalúa** | Capacidad del API para recibir uploads | Capacidad del worker para procesar videos |
| **Componente principal** | Core API (FastAPI) | Worker (Celery + FFmpeg) |
| **Tipo de operación** | Síncrona (request-response HTTP) | Asíncrona (procesamiento en background) |
| **Métrica principal** | Usuarios concurrentes (VUs) y latencia | Videos/minuto (throughput) |
| **Herramienta** | k6 (generador de carga HTTP) | Observación de métricas (RabbitMQ, Grafana) |
| **Escalado evaluado** | Auto Scaling Group (horizontal) | Concurrencia de workers (vertical/horizontal) |
| **Cuello de botella esperado** | Red, ALB, API, S3 uploads | CPU, FFmpeg, I/O de S3 |
| **Duración típica** | 20 minutos (prueba máxima) | Depende del lote (hasta que la cola se vacíe) |
| **Dependencia** | Independiente | Depende de Escenario 1 (videos en cola) |

---

## ¿Por qué son dos escenarios separados?

### Responsabilidades Diferentes

**Escenario 1** evalúa la **puerta de entrada** del sistema: ¿Qué tan rápido podemos recibir videos de usuarios?

**Escenario 2** evalúa el **procesamiento interno** del sistema: ¿Qué tan rápido podemos transcodificar los videos recibidos?

### Cuellos de Botella Independientes

El API puede manejar 50 uploads/minuto, pero el worker solo puede procesar 23 videos/minuto. Esto significa:
- El cuello de botella del API es diferente al del worker
- Optimizar uno no necesariamente optimiza el otro
- Ambos deben medirse por separado para entender la capacidad real del sistema

### Arquitectura Desacoplada

El sistema usa una arquitectura asíncrona:
1. API recibe el video y lo guarda → **rápido** (segundos)
2. API encola una tarea de procesamiento → **instantáneo**
3. Worker procesa el video cuando puede → **lento** (minutos)

Esta separación permite que el API sea responsivo (responde rápido al usuario) mientras el procesamiento ocurre en background. Por eso se evalúan por separado.

### Objetivos de Negocio Diferentes

**Escenario 1:** ¿Cuántos usuarios pueden subir videos simultáneamente sin degradación?
- Impacto: Experiencia del usuario al subir contenido

**Escenario 2:** ¿Cuánto tiempo tarda en estar disponible un video procesado?
- Impacto: Tiempo de espera para que el video esté listo para reproducción

---

## Relación entre los Escenarios

Aunque se evalúan por separado, los escenarios están relacionados:

### Flujo Completo

```
[Usuario] → [API: Escenario 1] → [RabbitMQ: Cola] → [Worker: Escenario 2] → [Video Procesado]
```

### Análisis de Capacidad Integrado

Si el API puede recibir 42.7 uploads/minuto (Escenario 1) pero el worker solo puede procesar 23 videos/minuto (Escenario 2), entonces:
- **Déficit:** 19.7 videos/minuto se acumularían en la cola bajo carga pico sostenida
- **Conclusión:** El worker es el cuello de botella del sistema end-to-end
- **Recomendación:** Escalar el worker para igualar o superar la capacidad del API

Esta es la razón por la cual ambos escenarios son necesarios: para identificar dónde está el verdadero cuello de botella del sistema completo.

---

## Resumen

### Escenario 1 responde:
- ¿Cuántos usuarios simultáneos soporta el API?
- ¿Cuál es la latencia bajo diferentes niveles de carga?
- ¿El Auto Scaling funciona correctamente?

### Escenario 2 responde:
- ¿Cuántos videos por minuto puede procesar el worker?
- ¿Cuánto tarda en procesarse un video?
- ¿El worker es el cuello de botella del sistema?

### Juntos responden:
- ¿Cuál es la capacidad real end-to-end del sistema?
- ¿Dónde están los cuellos de botella que limitan la capacidad?
- ¿Qué componente debe escalarse primero para aumentar la capacidad global?