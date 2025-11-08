# Arquitectura General

Esta página describe la arquitectura general del sistema ANB Rising Stars Showcase y su evolución a lo largo de las tres entregas. Para detalles específicos de cada entrega, consulta las páginas dedicadas: [Entrega 1](Entrega-1), [Entrega 2](Entrega-2), [Entrega 3](Entrega-3).

---

## Principios de Diseño

El sistema ANB Rising Stars Showcase está construido siguiendo principios de arquitectura de microservicios que garantizan escalabilidad, mantenibilidad y separación de responsabilidades. La arquitectura se ha diseñado para evolucionar desde un despliegue local hasta una solución completa en la nube con servicios gestionados y escalabilidad automática.

### Separación de Responsabilidades

Cada componente del sistema tiene una responsabilidad única y bien definida. El Core API maneja la lógica de negocio principal, el Auth Service se encarga exclusivamente de autenticación y autorización, el Worker procesa tareas asíncronas, y RabbitMQ actúa como message broker para desacoplar componentes.

### Procesamiento Asíncrono

Las tareas intensivas en recursos, como el procesamiento de videos, se ejecutan de forma asíncrona mediante colas de mensajes. Esto permite que la API responda rápidamente a los usuarios mientras el procesamiento ocurre en segundo plano, mejorando la experiencia del usuario y permitiendo mayor throughput.

### Observabilidad Integral

El sistema incorpora observabilidad completa desde el inicio, con métricas, logs y traces distribuidos. Esta estrategia permite monitorear el comportamiento del sistema, detectar problemas proactivamente y optimizar el rendimiento.

### Portabilidad y Flexibilidad

La arquitectura utiliza abstracciones como el Storage Adapter pattern, permitiendo que el mismo código funcione en diferentes entornos (local y nube) sin modificaciones. Esta flexibilidad facilita el desarrollo, las pruebas y la migración entre entornos.

---

## Evolución Arquitectónica

### Entrega 1: Fundamentos Locales

La primera entrega estableció los fundamentos de la arquitectura con un despliegue local usando Docker Compose. Todos los servicios se ejecutaban en un solo host, utilizando contenedores Docker para aislar y orquestar componentes. PostgreSQL se ejecutaba en contenedores, el almacenamiento se manejaba en volúmenes Docker locales, y Nginx actuaba como reverse proxy.

Esta arquitectura proporcionó una base sólida para el desarrollo y las pruebas, permitiendo que el equipo validara la funcionalidad completa del sistema antes de migrar a la nube.

### Entrega 2: Migración a AWS

La segunda entrega migró la aplicación a AWS, desplegando componentes en múltiples instancias EC2 independientes. Se utilizaron 6 instancias EC2 (t3.micro) distribuidas en una VPC, con PostgreSQL ejecutándose en contenedores Docker. El despliegue se automatizó completamente usando Terraform, y se implementó un stack de observabilidad que combinaba Prometheus, Grafana y Loki.

Esta migración demostró la portabilidad de la arquitectura y permitió al equipo experimentar con infraestructura distribuida, aunque aún requería gestión manual de escalado y disponibilidad.

### Entrega 3: Escalabilidad Automática

La tercera entrega introdujo servicios gestionados de AWS y escalabilidad automática. El Application Load Balancer reemplazó a Nginx, el Auto Scaling Group gestiona automáticamente la capacidad del Core API, Amazon RDS proporciona bases de datos gestionadas, y Amazon S3 almacena archivos de video. La observabilidad se mejoró con CloudWatch, complementando el stack open-source existente.

Esta evolución proporciona alta disponibilidad, escalabilidad automática y reducción de carga operacional, mientras mantiene la compatibilidad con el código existente mediante abstracciones bien diseñadas.

---

## Componentes del Sistema

### API Principal (Core)

El Core API es el componente central del sistema, implementando la lógica de negocio principal. Expone 9 endpoints RESTful documentados con OpenAPI/Swagger, maneja la gestión de videos, usuarios y estadísticas, y proporciona endpoints públicos para votación y rankings. Utiliza FastAPI como framework web, proporcionando alto rendimiento y documentación automática de la API.

### Servicio de Autenticación

El Auth Service se encarga exclusivamente de la gestión de identidad y acceso. Implementa registro y login de usuarios, genera tokens JWT con refresh tokens, valida sesiones y mantiene una base de datos PostgreSQL dedicada. Esta separación permite escalar y gestionar la autenticación independientemente del Core API.

### Worker de Procesamiento

El Worker procesa videos de forma asíncrona utilizando Celery y FFmpeg. Consume tareas desde RabbitMQ, realiza transformaciones de video (redimensionamiento, conversión, compresión, marca de agua), y actualiza el estado en la base de datos. El procesamiento es CPU-intensivo y requiere instancias EC2 con recursos adecuados.

### Message Broker

RabbitMQ actúa como message broker, desacoplando el Core API del Worker. Implementa colas durables, Dead Letter Queues para manejo de fallos, reintentos con backoff exponencial, y proporciona garantías de entrega. Esta arquitectura permite que el sistema maneje picos de carga y fallos transitorios de manera resiliente.

### Bases de Datos

El sistema utiliza PostgreSQL para almacenar datos relacionales. En las primeras entregas, PostgreSQL se ejecutaba en contenedores Docker, mientras que en la Entrega 3 se migró a Amazon RDS para obtener backups automáticos, patching y alta disponibilidad. Se mantienen dos instancias separadas: una para datos del Core API y otra para datos de autenticación.

### Almacenamiento

El almacenamiento de archivos ha evolucionado desde volúmenes Docker locales hasta Amazon S3. Esta migración proporciona durabilidad del 99.999999999%, escalabilidad ilimitada, y reduce la carga operacional. El sistema utiliza el patrón Storage Adapter para mantener compatibilidad entre entornos.

### Observabilidad

El stack de observabilidad combina herramientas open-source (Prometheus, Grafana, Loki) con servicios de AWS (CloudWatch). Prometheus recolecta métricas de servicios, Grafana visualiza dashboards, Loki agrega logs, y CloudWatch proporciona métricas de infraestructura AWS. Esta estrategia híbrida permite monitoreo completo del sistema.

---

## Patrones Arquitectónicos

### Microservicios

La arquitectura sigue el patrón de microservicios, separando funcionalidad en servicios independientes que se comunican mediante APIs y mensajes. Cada servicio puede desarrollarse, desplegarse y escalar independientemente.

### Message Queue Pattern

El procesamiento asíncrono utiliza colas de mensajes para desacoplar componentes. El Core API publica tareas en RabbitMQ, y el Worker consume estas tareas de forma asíncrona, permitiendo que el sistema maneje cargas variables sin bloquear las respuestas a los usuarios.

### Storage Adapter Pattern

El sistema utiliza el patrón Storage Adapter para abstraer el almacenamiento de archivos. Diferentes implementaciones (LocalStorageAdapter, S3StorageAdapter) implementan la misma interfaz, permitiendo que el código funcione en diferentes entornos sin modificaciones.

### Health Checks

Todos los servicios exponen endpoints de health check que permiten a los balanceadores de carga y sistemas de monitoreo verificar su estado. Esto es esencial para la alta disponibilidad y el escalado automático.

---

## Consideraciones de Escalabilidad

### Escalado Horizontal

La arquitectura está diseñada para escalar horizontalmente agregando más instancias de servicios. El Core API puede escalar mediante Auto Scaling Groups, y se pueden agregar workers adicionales para aumentar la capacidad de procesamiento.

### Escalado Vertical

Algunos componentes, como las bases de datos y workers, pueden beneficiarse del escalado vertical aumentando el tamaño de las instancias. Sin embargo, el escalado horizontal es generalmente preferible para mayor flexibilidad.

### Limitaciones y Trade-offs

Cada entrega enfrenta diferentes limitaciones (recursos locales, límites de AWS Academy, costos) que influyen en las decisiones arquitectónicas. La evolución del sistema demuestra cómo se pueden hacer trade-offs pragmáticos mientras se mantiene la capacidad de crecer en el futuro.

---

## Seguridad

### Autenticación y Autorización

El sistema utiliza JWT para autenticación, con tokens que expiran después de 24 horas. El Auth Service valida credenciales y genera tokens firmados, mientras que el Core API valida estos tokens en cada petición.

### Segregación de Datos

Los datos de autenticación se almacenan en una base de datos separada, limitando el acceso y mejorando la seguridad. Las credenciales se hashean usando bcrypt antes de almacenarse.

### Seguridad de Red

Los security groups implementan el principio de least privilege, permitiendo únicamente el tráfico necesario entre componentes. En la Entrega 3, todas las instancias EC2 están en una VPC con security groups configurados adecuadamente.

---

## Enlaces Relacionados

* [Modelo de Datos](Arquitectura-Modelo-de-Datos) - Estructura de datos y relaciones
* [Documentación de API](Arquitectura-API-Documentation) - Especificación de endpoints
* [Entrega 1](Entrega-1) - Arquitectura de despliegue local
* [Entrega 2](Entrega-2) - Arquitectura en AWS EC2
* [Entrega 3](Entrega-3) - Arquitectura con servicios gestionados AWS

---

**Última actualización:** Noviembre 2025

