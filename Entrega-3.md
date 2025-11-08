---
# *Arquitectura Entrega 3*
### --> ¡¡OJO: PARA VER MEJOR los DIAGRAMA ES MEJOR ABRIR EN NUEVA PESTAÑA!!<--
## Diagrama de Despliegue

<img width="1250" height="1150" alt="diagrama_despliegue_entrega3" src="https://github.com/user-attachments/assets/c1310327-11ea-46f7-bc35-f0a46bf2f707" />

## Diagrema de Flujo
<img width="800" height="1250" alt="diagrama_flujo_entrega3" src="https://github.com/user-attachments/assets/bb7e76f9-d3d7-4169-a85f-72541a73e04b" />

## Diagrama de componentes
<img width="1000" height="800" alt="diagrama_componentes_entrega3" src="https://github.com/user-attachments/assets/053c07a1-7278-4217-bc4d-e7606be962fa" />
---


# Arquitectura de la Solución ANB Rising Stars Showcase en AWS

**Fecha:** 2025-11-08
**Autores:** Equipo de Desarrollo - Universidad de los Andes

---

## Contexto

ANB Rising Stars Showcase es una plataforma web diseñada para centralizar y procesar videos de baloncesto de jugadores emergentes. Esta tercera entrega presenta la migración completa de la arquitectura hacia Amazon Web Services (AWS), manteniendo la coherencia con los principios de diseño establecidos en entregas anteriores mientras se aprovechan las capacidades de escalabilidad, disponibilidad y observabilidad que ofrece la nube.

La arquitectura actual implementa un sistema de microservicios distribuido en AWS que combina servicios gestionados con infraestructura personalizada sobre EC2. A diferencia de enfoques completamente serverless o basados en servicios gestionados como Amazon SQS, esta solución mantiene componentes críticos como RabbitMQ sobre EC2 para preservar las garantías de entrega AMQP y la integración nativa con Celery, evitando refactorizaciones profundas del código de procesamiento de tareas.

---

## 1. Evolución Arquitectónica: De Local a la Nube

### 1.1 Arquitectura Anterior (Entrega 2)

La segunda entrega implementó una arquitectura completamente local basada en contenedores Docker, utilizando Docker Compose para orquestar todos los servicios. En esta configuración, Nginx actuaba como proxy reverso y balanceador de carga, dirigiendo las peticiones HTTP hacia instancias de la API construida con FastAPI. El procesamiento asíncrono de videos se realizaba mediante workers de Celery que consumían tareas desde un broker que podía ser RabbitMQ o Redis, dependiendo de la configuración.

La persistencia de datos se manejaba con PostgreSQL ejecutándose en un contenedor local, mientras que todos los archivos de video (tanto originales como procesados) se almacenaban en el sistema de archivos local del host. La observabilidad era limitada, dependiendo principalmente de logs locales con soporte opcional para Prometheus y Grafana cuando se requerían métricas más detalladas.

El escalado en esta arquitectura era completamente manual, requiriendo ajustes en el archivo `docker-compose.yml` para modificar el número de réplicas de la API o los workers. No existía alta disponibilidad real, ya que todos los componentes se ejecutaban en una única máquina, creando un punto único de falla.

### 1.2 Arquitectura Actual (Entrega 3 - AWS)

La migración a AWS ha transformado fundamentalmente la infraestructura manteniendo la compatibilidad con el código existente. La nueva arquitectura se despliega en una VPC dedicada (10.0.0.0/16) distribuida en dos zonas de disponibilidad de la región us-east-1 (us-east-1a y us-east-1b), utilizando subredes públicas que se conectan directamente a Internet a través de un Internet Gateway.

El componente de exposición evolucionó de Nginx a un Application Load Balancer (ALB) de AWS, que distribuye el tráfico HTTP entrante hacia múltiples servicios backend mediante target groups específicos. El ALB maneja el enrutamiento basado en rutas, dirigiendo `/api/*` hacia las instancias del Core API, `/auth/*` hacia el servicio de autenticación, `/grafana/*` hacia la interfaz de observabilidad y `/rabbitmq/*` hacia la consola de administración de RabbitMQ.

La capa de aplicación se compone de varios componentes especializados. El Core API, que implementa la lógica de negocio principal para gestión de videos, usuarios y estadísticas, se ejecuta en un Auto Scaling Group (ASG) configurado con un mínimo de 1 instancia, un máximo de 3 y un valor deseado de 1 instancia tipo t3.small. El escalado automático se controla mediante una política de Target Tracking basada en el uso promedio de CPU, establecida en 60%. Cuando la carga sostenida supera este umbral durante aproximadamente 5 minutos, el ASG provisiona instancias adicionales automáticamente.

El servicio de autenticación (Auth Service) se ejecuta en una instancia EC2 fija de tipo t3.small. Esta decisión arquitectónica responde al patrón de carga relativamente estable de las operaciones de autenticación y autorización, que no requieren el mismo nivel de elasticidad que el Core API. El Auth Service gestiona el ciclo de vida completo de sesiones de usuario, emisión de tokens JWT con expiración de 24 horas y validación de credenciales.

El procesamiento asíncrono de videos se mantiene con Celery, pero el worker se ejecuta en una instancia EC2 fija de tipo t3.large. La selección de este tipo de instancia responde directamente a los requisitos computacionales de FFmpeg, que realiza operaciones intensivas de redimensionamiento (720p), conversión de códec (H.264) y compresión de video. A diferencia del Core API, el worker no utiliza Auto Scaling Group, manteniendo una capacidad de procesamiento constante y predecible.

El componente más significativo que se mantiene desde la arquitectura anterior es RabbitMQ, que se ejecuta en una instancia EC2 dedicada de tipo t3.small. Esta decisión preserva la semántica AMQP que Celery espera, incluyendo el soporte para colas con dead-letter queues (DLQ), confirmaciones de mensajes (ACK/NACK) y garantías de entrega. RabbitMQ expone tres puertos críticos: 5672 para AMQP (consumido por Core API y Worker), 15672 para la interfaz de administración web (accesible vía ALB) y 15692 para métricas de Prometheus mediante el plugin rabbitmq_prometheus.

### 1.3 Persistencia y Almacenamiento

La persistencia de datos evolucionó hacia servicios gestionados de AWS. Se implementaron dos instancias separadas de Amazon RDS ejecutando PostgreSQL, ambas de tipo db.t3.micro. La primera instancia (anb-core-rds) almacena toda la información del Core API: registros de videos, usuarios, estadísticas y estados de procesamiento. La segunda instancia (anb-auth-rds) se dedica exclusivamente a datos de autenticación, incluyendo credenciales de usuario y sesiones activas.

Cada instancia RDS está configurada con almacenamiento auto-escalable que comienza en 20 GB y puede crecer automáticamente hasta 100 GB según la demanda. Se mantienen backups automáticos con 7 días de retención y encriptación en reposo habilitada. Dado el entorno de AWS Academy y consideraciones de costo, Multi-AZ está deshabilitado, aunque en producción real se recomendaría habilitarlo para alta disponibilidad.

El almacenamiento de archivos migró completamente del sistema de archivos local a Amazon S3, utilizando un bucket único (anb-basketball-bucket) organizado en tres prefijos lógicos: `/uploads/` para videos originales subidos por usuarios, `/processed/` para videos procesados por el worker y `/assets/` para recursos estáticos de la aplicación. El bucket tiene versionado habilitado, encriptación AES-256 por defecto y bloqueo de acceso público, requiriendo que todo acceso se realice mediante roles IAM.

Una diferencia arquitectónica importante respecto a patrones comunes de AWS es que la implementación actual no utiliza presigned URLs para subida o descarga de archivos. En su lugar, todos los archivos fluyen a través de la API utilizando boto3 (AWS SDK para Python). El Core API recibe los uploads del cliente como multipart/form-data, valida el contenido y luego realiza un PUT a S3 usando credenciales IAM de la instancia EC2. De manera similar, las descargas se manejan mediante streaming: el Core API ejecuta un GET a S3 y transmite el contenido al cliente.

Esta decisión responde a la implementación del patrón Storage Adapter mediante factory pattern en el código. El método `get_storage()` retorna diferentes implementaciones según el entorno: S3StorageAdapter en producción AWS y LocalStorageAdapter en desarrollo local. Este diseño permite ejecutar la misma aplicación en ambos contextos sin cambios de código, simplificando el desarrollo y las pruebas locales.

### 1.4 Observabilidad Integral

La arquitectura implementa una estrategia de observabilidad híbrida que combina servicios gestionados de AWS con soluciones open-source. CloudWatch actúa como el repositorio central para logs y métricas de todos los componentes AWS: instancias EC2 del ASG (Core API), Auth Service, Worker, RabbitMQ y las instancias RDS. Las métricas de RDS incluyen uso de CPU, IOPS, conexiones activas y latencia de queries, mientras que las métricas EC2 abarcan CPU, memoria, red y disco.

Complementando CloudWatch, se despliega un stack de observabilidad open-source en una instancia EC2 dedicada de tipo t3.small que ejecuta Prometheus, Grafana y Loki. Prometheus se configura para realizar scraping de endpoints de métricas expuestos por diversos componentes: Auth Service expone métricas en el puerto 8001, RabbitMQ en el puerto 15692 mediante el plugin de Prometheus y el Worker en el puerto 9100 usando node_exporter.

Un aspecto importante es que Prometheus no realiza scraping del Core API. Dado que las instancias del ASG tienen IPs dinámicas que cambian con cada escalado, mantener la configuración de targets de Prometheus actualizada resultaría operacionalmente complejo. En su lugar, se utiliza CloudWatch como datasource en Grafana para visualizar las métricas del Core API, aprovechando la integración nativa que CloudWatch tiene con los ASG.

Loki complementa el stack recolectando logs de todos los servicios mediante Promtail, que se ejecuta como agente en cada instancia EC2. Estos logs se centralizan y pueden consultarse directamente desde Grafana, proporcionando una vista unificada de logs, métricas de Prometheus y métricas de CloudWatch en un único punto de acceso.

---

## 2. Flujo de Procesamiento de Videos

El flujo completo de procesamiento de un video en la plataforma ilustra cómo interactúan todos los componentes de la arquitectura a través de cuatro fases claramente diferenciadas.

### 2.1 Fase de Autenticación

Todo flujo comienza con la autenticación del usuario. El cliente envía credenciales mediante una petición POST al endpoint `/auth/api/v1/login`, que el ALB enruta hacia el Auth Service. Este servicio consulta la base de datos anb-auth-rds para validar las credenciales y, si son correctas, genera un token JWT firmado con expiración de 24 horas. El token se retorna al cliente, quien debe incluirlo en todas las peticiones subsiguientes mediante el header `Authorization: Bearer {token}`.

El Auth Service registra todos los eventos de autenticación en CloudWatch, permitiendo auditorías de acceso y detección de patrones anómalos de login.

### 2.2 Fase de Subida de Video

Cuando un usuario desea subir un video, el cliente envía una petición POST al endpoint `/api/videos` incluyendo el token JWT y el archivo de video como multipart/form-data. El ALB enruta esta petición hacia una de las instancias disponibles del Core API en el ASG. La instancia seleccionada realiza varias validaciones: primero verifica la validez del JWT, luego valida el formato del archivo (MP4, AVI o MKV) y finalmente verifica que el usuario tenga permisos para subir videos.

Una vez superadas las validaciones, el Core API crea un registro en la base de datos anb-core-rds en la tabla `videos` con status `UPLOADED`, generando un identificador único (video_id). Posteriormente, utiliza boto3 para realizar un PUT del archivo a S3 bajo la ruta `/uploads/{video_id}.mp4`. El almacenamiento del archivo puede tomar varios segundos dependiendo del tamaño, pero el Core API maneja este proceso de forma síncrona.

Inmediatamente después de confirmar que el archivo está en S3, el Core API publica una tarea de Celery hacia RabbitMQ usando el método `send_task('process_video', args=[video_id])`, especificando la cola `video_processing`. RabbitMQ confirma la recepción de la tarea retornando un task_id, que el Core API incluye en la respuesta al cliente junto con el video_id y el status actual.

El cliente recibe una respuesta HTTP 201 Created con los metadatos del video, permitiéndole consultar el progreso del procesamiento posteriormente. Durante todo este flujo, el Core API registra eventos en CloudWatch y expone métricas que CloudWatch recolecta automáticamente.

### 2.3 Fase de Procesamiento Asíncrono

El Worker de Celery ejecutándose en la instancia EC2 t3.large mantiene una conexión persistente con RabbitMQ, consumiendo mensajes de la cola `video_processing`. Cuando detecta una nueva tarea, RabbitMQ entrega el mensaje al worker, quien comienza el procesamiento.

El primer paso es actualizar el status del video en la base de datos anb-core-rds a `PROCESSING`, indicando que el trabajo ha comenzado. El worker utiliza psycopg (cliente PostgreSQL síncrono) para esta operación, dado que Celery workers tradicionalmente no utilizan event loops asíncronos.

A continuación, el worker descarga el video original desde S3 usando boto3, ejecutando un GET de `/uploads/{video_id}.mp4`. El archivo se guarda temporalmente en el disco local de la instancia EC2. Una vez disponible localmente, el worker invoca FFmpeg mediante subprocess para realizar tres operaciones principales: redimensionar el video a resolución 720p, convertir el códec a H.264 (ampliamente compatible) y aplicar compresión para reducir el tamaño del archivo manteniendo calidad aceptable.

El procesamiento con FFmpeg es CPU-intensivo y puede tomar varios minutos dependiendo de la duración y calidad del video original. Una vez completado, el worker sube el video procesado a S3 bajo la ruta `/processed/{video_id}_720p.mp4`, nuevamente usando boto3.

Finalmente, el worker actualiza el registro en anb-core-rds, cambiando el status a `COMPLETED` y almacenando la URL del archivo procesado en el campo `processed_url`. Como último paso crítico, el worker envía un ACK (acknowledgment) a RabbitMQ confirmando que la tarea se completó exitosamente, lo que elimina el mensaje de la cola.

Si en cualquier punto del procesamiento ocurre un error (falla de red, FFmpeg crash, error de S3), el worker puede enviar un NACK (negative acknowledgment) o simplemente no enviar ACK, lo que causa que RabbitMQ reintente la entrega del mensaje después del visibility timeout. Si los reintentos fallan repetidamente, el mensaje se redirige automáticamente a la dead-letter queue (DLQ) `video_processing.dlq` para investigación manual.

Durante todo el procesamiento, el worker registra logs detallados en CloudWatch y expone métricas en el puerto 9100 que Prometheus scrapea periódicamente.

### 2.4 Fase de Consulta y Descarga

El cliente puede consultar el estado de su video en cualquier momento enviando una petición GET a `/api/videos/{video_id}`. El ALB enruta esta petición al Core API, quien consulta anb-core-rds para obtener los metadatos del video, incluyendo su status actual (`UPLOADED`, `PROCESSING` o `COMPLETED`). El Core API retorna esta información al cliente, permitiéndole conocer si el procesamiento ha finalizado.

Una vez que el status es `COMPLETED`, el cliente puede descargar el video procesado mediante una petición GET a `/api/videos/{video_id}/download`. El Core API valida los permisos del usuario y luego ejecuta un GET a S3 para obtener el archivo de `/processed/{video_id}_720p.mp4`. En lugar de descargar el archivo completo a memoria, el Core API establece un stream, leyendo el archivo en chunks de S3 y transmitiéndolos inmediatamente al cliente. Este enfoque de streaming minimiza el uso de memoria en las instancias EC2 y permite descargas de archivos grandes.

Como se mencionó anteriormente, esta arquitectura no implementa presigned URLs de S3, que permitirían al cliente descargar directamente desde S3 sin pasar por la API. La decisión de mantener las descargas a través de la API preserva el control centralizado de permisos y permite auditar todos los accesos a archivos.

---

## 3. Componentes y Conectores

La vista de componentes y conectores describe la estructura lógica de la aplicación y las interfaces de comunicación entre componentes.

### 3.1 Capa de Exposición

El Application Load Balancer (ALB) actúa como único punto de entrada para todo el tráfico HTTP externo. Opera en el puerto 80 (HTTP) y está configurado con cuatro target groups principales, cada uno con su health check específico. El target group del Core API verifica el endpoint `/api/health`, el de Auth Service consulta `/auth/api/v1/status`, el de Grafana verifica `/grafana/api/health` y el de RabbitMQ confirma que el puerto 15672 responda.

El ALB implementa enrutamiento basado en rutas (path-based routing) mediante listener rules que inspeccionan la URL de cada petición y la dirigen al target group correspondiente. Esta configuración permite consolidar múltiples servicios backend detrás de un único DNS público, simplificando la configuración de clientes y reduciendo costos de IPs elásticas.

### 3.2 Capa de Aplicación

El Core API implementa la lógica de negocio fundamental de la plataforma. Expuesto en el puerto 8000 de cada instancia EC2, maneja operaciones CRUD para videos, usuarios y estadísticas. Se conecta a anb-core-rds mediante un pool de conexiones PostgreSQL configurado con 20 conexiones máximas, utilizando SQLAlchemy como ORM asíncrono. Las operaciones de almacenamiento se abstraen mediante el Storage Adapter, que en AWS utiliza boto3 para todas las interacciones con S3. La publicación de tareas se realiza mediante el cliente de Celery configurado con RabbitMQ como broker en el puerto 5672.

El Auth Service, ejecutándose en el puerto 8001, se especializa en gestión de identidad y acceso. Mantiene su propio pool de conexiones a anb-auth-rds con un máximo de 10 conexiones, optimizado para el patrón de carga típico de autenticación. Implementa bcrypt para hashing de passwords y PyJWT para generación y validación de tokens. Expone métricas de Prometheus en `/metrics`, permitiendo monitorear tasas de login, fallos de autenticación y latencias.

El Worker de Celery consume tareas desde RabbitMQ usando el protocolo AMQP en el puerto 5672. A diferencia del Core API que usa conexiones asíncronas, el worker emplea psycopg (cliente síncrono de PostgreSQL) para actualizaciones de estado en anb-core-rds, ya que las tareas de Celery son inherentemente síncronas. El procesamiento de video se realiza invocando FFmpeg como subproceso externo, aprovechando las capacidades de la instancia t3.large. El worker expone métricas mediante node_exporter en el puerto 9100.

El componente de Observabilidad consolida Prometheus (puerto 9090), Grafana (puerto 3000) y Loki (puerto 3100). Prometheus scrapea métricas de Auth Service, RabbitMQ y Worker cada 15 segundos, además de configurar CloudWatch como datasource para acceder a métricas del ASG y RDS. Grafana proporciona dashboards pre-configurados que visualizan métricas de todas las fuentes. Loki agrega logs recolectados por Promtail de todas las instancias EC2.

### 3.3 Capa de Datos

Amazon RDS PostgreSQL proporciona persistencia relacional mediante dos instancias aisladas. Esta separación de bases de datos sigue el principio de segregación de responsabilidades, permitiendo escalar, hacer backup y administrar independientemente los datos de autenticación y los datos del negocio. Ambas instancias están en la misma VPC, accesibles en el puerto estándar 5432.

Amazon S3 proporciona almacenamiento de objetos altamente duradero (99.999999999% durability). La organización en prefijos lógicos (`/uploads/`, `/processed/`, `/assets/`) facilita la gestión de lifecycle policies futuras, como transicionar archivos antiguos a S3 Glacier o eliminar uploads que nunca se procesaron. Todo acceso a S3 se realiza mediante el SDK boto3 usando credenciales temporales de AWS Academy configuradas como variables de entorno en las instancias EC2 (ver sección 4.3 para detalles sobre gestión de credenciales).

### 3.4 Capa de Integración

RabbitMQ implementa el patrón de mensajería asíncrona que desacopla la API del procesamiento intensivo. La cola principal `video_processing` recibe tareas del Core API y las entrega a workers disponibles. La configuración incluye una dead-letter queue `video_processing.dlq` que captura mensajes que fallaron múltiples veces, permitiendo investigación y reprocesamiento manual.

La semántica de entrega de RabbitMQ es at-least-once con confirmaciones explícitas (ACK/NACK). Un mensaje permanece en la cola hasta que el worker confirma su procesamiento exitoso. Si el worker falla o se desconecta antes de enviar ACK, RabbitMQ reasigna automáticamente el mensaje a otro worker. Esta garantía asegura que ningún video quede sin procesar debido a fallos transitorios.

RabbitMQ expone tres interfaces de conectividad: AMQP en 5672 para el tráfico de mensajes de producción, HTTP en 15672 para la consola de administración (accesible vía ALB para operadores) y Prometheus en 15692 para scraping de métricas operacionales como longitud de colas, tasa de mensajes y conexiones activas.

### 3.5 Capa de Observabilidad

CloudWatch recolecta logs y métricas de todos los componentes AWS. Los logs se organizan en log groups separados por servicio (`/aws/ec2/core-api`, `/aws/ec2/auth`, `/aws/ec2/worker`, `/aws/rds/core`, `/aws/rds/auth`), facilitando consultas y análisis. Las métricas incluyen tanto métricas estándar de AWS (CPUUtilization, NetworkIn, DatabaseConnections) como métricas custom publicadas por las aplicaciones mediante boto3.

La integración entre CloudWatch y Grafana permite visualizar métricas de AWS junto con métricas de Prometheus en dashboards unificados. Por ejemplo, un dashboard de salud del sistema puede mostrar CPU del ASG (desde CloudWatch), longitud de la cola de RabbitMQ (desde Prometheus) y latencia de queries de PostgreSQL (desde CloudWatch RDS) en un único panel.

---

## 4. Seguridad y Redes

La arquitectura implementa defensa en profundidad mediante múltiples capas de seguridad.

### 4.1 Arquitectura de Red

La VPC 10.0.0.0/16 utiliza dos subredes públicas distribuidas en zonas de disponibilidad separadas: 10.0.1.0/24 en us-east-1a y 10.0.2.0/24 en us-east-1b. Esta distribución multi-AZ proporciona resiliencia ante fallos de una zona de disponibilidad completa. El ALB se despliega automáticamente en ambas zonas, distribuyendo el tráfico entre instancias disponibles en cualquier zona.

La decisión de utilizar subredes públicas con Internet Gateway en lugar de subredes privadas con NAT Gateway responde principalmente a consideraciones de costo en el entorno AWS Academy. En producción real, se recomendaría colocar las instancias EC2 en subredes privadas, exponiendo solo el ALB en subredes públicas y utilizando NAT Gateway o VPC Endpoints para acceso saliente a S3, RDS y servicios de AWS.

### 4.2 Security Groups

La seguridad de red se implementa mediante security groups que actúan como firewalls stateful a nivel de instancia:

**anb-alb-sg** permite tráfico HTTP en puerto 80 desde cualquier origen (0.0.0.0/0), ya que el ALB debe ser públicamente accesible.

**anb-core-sg** (Core API ASG) permite puerto 8000 desde el ALB y desde el security group de observabilidad (para scraping), además de SSH en puerto 22 desde IPs de administración.

**anb-auth-sg** (Auth Service) permite puerto 8001 desde el ALB, Core API y Observabilidad, puerto 8080 para métricas adicionales y SSH 22.

**anb-worker-sg** permite puerto 9100 desde Observabilidad para node_exporter y SSH 22 para administración.

**anb-mq-sg** (RabbitMQ) permite puerto 5672 desde Core API y Worker (AMQP), puerto 15672 desde el ALB y administradores (management console), puerto 15692 desde Observabilidad (Prometheus) y SSH 22.

**anb-obs-sg** (Observability) permite puerto 3000 (Grafana) y 9090 (Prometheus) desde el ALB y administradores, además de SSH 22.

**anb-rds-sg** permite puerto 5432 desde Core API, Auth Service, Worker y administradores, permitiendo acceso a las bases de datos solo desde componentes autorizados.

Esta configuración implementa el principio de least privilege, donde cada componente tiene acceso únicamente a los puertos y orígenes estrictamente necesarios para su función.

### 4.3 Gestión de Credenciales en AWS Academy Labs

La arquitectura desplegada en AWS Academy Labs enfrenta restricciones significativas en la gestión de credenciales que difieren fundamentalmente de entornos de producción. AWS Academy no proporciona acceso completo al servicio IAM, lo que impide crear roles personalizados, instance profiles o políticas de permisos granulares.

#### Credenciales Temporales de AWS

El modelo de autenticación se basa en credenciales de sesión temporal proporcionadas por AWS Academy. Cada sesión de laboratorio genera un conjunto de tres elementos: `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY` y `AWS_SESSION_TOKEN`. Estas credenciales tienen una duración limitada (típicamente varias horas) y expiran automáticamente cuando finaliza la sesión del laboratorio.

Cuando el equipo necesita desplegar o actualizar la infraestructura, el proceso comienza obteniendo las credenciales actuales desde la interfaz de AWS Academy Lab, específicamente desde la pestaña "AWS Details" o "Credentials". Estas credenciales se configuran localmente usando el script PowerShell `setup-aws-env.ps1` (en Windows) o exportándolas como variables de entorno en el shell (Linux/macOS).

Terraform, durante la ejecución de `terraform apply`, lee estas credenciales desde las variables de entorno del sistema local. Crucialmente, Terraform también pasa estas mismas credenciales a las instancias EC2 mediante el mecanismo de user-data, inyectándolas como variables de entorno en cada instancia durante el aprovisionamiento inicial.

#### Acceso a S3 desde Aplicaciones

El Core API y el Worker acceden a S3 usando boto3 (AWS SDK para Python), que automáticamente detecta y utiliza las credenciales configuradas como variables de entorno en las instancias EC2. Durante el arranque de cada instancia, el script de user-data configura:

```bash
export AWS_ACCESS_KEY_ID="ASIA..."
export AWS_SECRET_ACCESS_KEY="..."
export AWS_SESSION_TOKEN="..."
export AWS_REGION="us-east-1"
```

Cuando boto3 se inicializa en el código Python (por ejemplo, al crear un cliente S3 con `boto3.client('s3')`), la librería busca credenciales en este orden: variables de entorno, archivos de configuración AWS CLI (`~/.aws/credentials`) e instance metadata service. En este despliegue, encuentra las credenciales en las variables de entorno y las utiliza para firmar todas las peticiones a S3.

#### Limitaciones Operacionales

Esta arquitectura de credenciales introduce desafíos operacionales significativos. Cuando las credenciales de sesión expiran (lo que ocurre inevitablemente al finalizar la sesión del laboratorio o después del período de timeout), las instancias EC2 que continúan ejecutándose pierden acceso a S3 y potencialmente a otros servicios AWS. Los síntomas incluyen fallos en uploads de videos, errores de boto3 con mensajes de "InvalidAccessKeyId" o "ExpiredToken", y registros de errores en CloudWatch.

La única solución es redesplegar completamente la infraestructura. El proceso requiere obtener nuevas credenciales desde AWS Academy, actualizar las variables de entorno locales, y ejecutar `terraform apply` nuevamente. Terraform destruye y recrea las instancias EC2, inyectando las nuevas credenciales válidas en el user-data. Este ciclo de destrucción-recreación implica downtime completo de la aplicación y pérdida de cualquier estado efímero en las instancias.

Un aspecto positivo es que RDS y S3, siendo servicios gestionados de AWS, persisten independientemente del ciclo de vida de las credenciales o las instancias EC2. Los datos en bases de datos y archivos en S3 se mantienen intactos entre despliegues, aunque las credenciales cambien.

#### Permisos del LabRole

Aunque el equipo no puede crear o modificar roles IAM, las credenciales temporales están asociadas implícitamente con un role predefinido llamado LabRole que AWS Academy configura en cada cuenta de laboratorio. Este role tiene permisos amplios que incluyen:

- **EC2**: Crear, modificar y terminar instancias, security groups, subnets, VPCs
- **RDS**: Crear y gestionar instancias de bases de datos
- **S3**: Operaciones completas (crear buckets, PUT, GET, DELETE objetos)
- **ELB/ALB**: Crear y configurar balanceadores de carga
- **CloudWatch**: Publicar logs y métricas

Los permisos específicos del LabRole pueden verificarse en la consola web de AWS navegando a IAM → Roles → LabRole → Permissions, aunque solo para lectura. Esta visibilidad permite confirmar que el role tiene los permisos necesarios para las operaciones que la aplicación requiere.

#### Credenciales de RDS

Las credenciales de las bases de datos RDS (usuario `anb_user` y password configurado en `terraform.tfvars`) se gestionan de manera completamente independiente de las credenciales de AWS. Estas credenciales se establecen durante la creación de las instancias RDS y permanecen válidas indefinidamente (no expiran con las sesiones de laboratorio).

Las aplicaciones reciben estas credenciales mediante variables de entorno inyectadas en el archivo `.env` que el user-data genera automáticamente:

```
DATABASE_URL=postgresql+asyncpg://anb_user:PASSWORD@anb-core-rds.xxxxx.us-east-1.rds.amazonaws.com:5432/anb_core
```
---

## 5. Escalabilidad y Rendimiento

### 5.1 Auto Scaling del Core API

El Auto Scaling Group del Core API implementa escalado reactivo basado en uso de CPU mediante una política de Target Tracking. Esta política monitorea continuamente la métrica CPUUtilization promedio de todas las instancias en el ASG. Cuando el promedio supera el target de 60% durante un período de evaluación (típicamente 5 minutos con 3 data points de 1 minuto), el ASG incrementa la capacidad deseada en 1 instancia.

El cooldown period de 300 segundos (5 minutos) evita scaling thrashing, donde el sistema escalaría arriba y abajo rápidamente en respuesta a fluctuaciones transitorias de carga. Durante el cooldown, el ASG ignora alarmas adicionales, permitiendo que las nuevas instancias comiencen a recibir tráfico y estabilicen la métrica de CPU.

El escalado hacia abajo ocurre cuando la CPU promedio cae por debajo del 60% durante el mismo período de evaluación. El ASG termina gradualmente instancias excedentes, respetando los health checks y connection draining para evitar interrumpir peticiones en curso.

El límite máximo de 3 instancias responde a restricciones de AWS Academy (32 vCPUs totales). En producción, este límite se ajustaría según análisis de capacidad y pruebas de carga, potencialmente permitiendo 10-20 instancias durante picos de tráfico.

### 5.2 Pool de Conexiones a RDS

Cada instancia del Core API mantiene un pool de hasta 20 conexiones a anb-core-rds. Con 3 instancias en ejecución, el total de conexiones puede alcanzar 60. PostgreSQL en db.t3.micro soporta máximo 82 conexiones aproximadamente (fórmula: 80 + max_connections configurado). Esto deja margen para conexiones de Auth Service (10 por instancia), Worker y administradores.

El tamaño del pool se ajusta considerando el patrón de concurrencia de FastAPI. Cada petición HTTP puede requerir múltiples queries (selects, inserts, updates), pero FastAPI libera conexiones rápidamente gracias a su naturaleza asíncrona. Un pool de 20 conexiones puede soportar fácilmente 100-200 peticiones concurrentes si las queries son eficientes.

### 5.3 Capacidad de Procesamiento de Workers

El Worker fijo de tipo t3.large proporciona 2 vCPUs y 8 GB de RAM. FFmpeg es CPU-bound durante la conversión y compresión de video, utilizando típicamente ambas vCPUs al 100% durante el procesamiento. El worker está configurado para procesar 1 tarea a la vez (concurrency=1), evitando saturar la CPU con múltiples procesos FFmpeg simultáneos que degradarían el rendimiento de todos.

---

## Conclusiones

La arquitectura actual de ANB Rising Stars Showcase en AWS representa una evolución significativa respecto a la implementación local, aprovechando servicios gestionados de AWS donde aportan valor (RDS, S3, CloudWatch, ALB) mientras mantiene componentes críticos sobre EC2 cuando la compatibilidad con el stack tecnológico existente lo justifica (RabbitMQ, Workers).

El diseño prioriza pragmatismo sobre pureza arquitectónica, reconociendo las restricciones del entorno AWS Academy (límites de vCPU, costos) y la necesidad de minimizar refactorizaciones profundas del código existente. El resultado es una arquitectura híbrida que proporciona escalabilidad automática para el Core API, almacenamiento duradero en S3, alta disponibilidad mediante distribución multi-AZ y observabilidad integral con CloudWatch, Prometheus y Grafana.

La arquitectura está preparada para crecer: el ASG puede escalar hasta límites configurables, workers adicionales se pueden agregar horizontalmente, RDS puede escalar verticalmente o migrar a instancias mayores, y S3 escala ilimitadamente. El código limpio con abstracciones como el Storage Adapter facilita futuras migraciones tecnológicas si se vuelven necesarias.

Esta entrega establece una base sólida de infraestructura en la nube que el equipo puede operar, monitorear y evolucionar conforme la plataforma ANB Rising Stars Showcase crece y madura.