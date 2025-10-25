## Arquitectura del Análisis Sonar

<img width="800" height="800" alt="Diagrama" src="https://github.com/user-attachments/assets/184b8e2c-9a1d-4b27-97a6-9d7fd0081eb6" />

Este repositorio es un monorepo con tres servicios: API Service (core/), Auth Service (auth_service/) y Worker Service (worker/). El pipeline de CI en GitHub Actions ejecuta, por cada carpeta de módulo:

- Build & Unit Tests: instala dependencias y corre pruebas del módulo.
- Coverage Reports: genera coverage.xml por módulo.
- Sonar Scanner Analysis: envía los reportes al servidor SonarQube (instalado en una instancia EC2 en AWS), donde se almacenan y visualizan los resultados. La base de datos de SonarQube es PostgreSQL (volumen interno).

<img width="893" height="537" alt="actions" src="https://github.com/user-attachments/assets/36cd9421-9324-4bd3-8cd8-70768b5abdd2" />


Flujo (relacionado con el diagrama):
- Los cambios en el repositorio disparan el pipeline de GitHub Actions para cada módulo.
- El pipeline produce artefactos de cobertura y ejecuta el scanner de Sonar.
- El servidor de SonarQube recibe los análisis y expone los proyectos de cada servicio para consulta desde el navegador del desarrollador.

Notas del monorepo:
- Cada servicio tiene su propio sonar-project.properties y su configuración de pruebas/cobertura independiente.
- El pipeline está configurado para analizar únicamente la rama develop (evitando ramas ajenas al flujo principal).

---

## Estado por servicio

### API Service (core)

<img width="1000" height="500" alt="core" src="https://github.com/user-attachments/assets/a29d6b1c-323f-40a1-a954-8098caf93d7f" />

Estado: Quality Gate Passed

* Coverage: 64.7% → aceptable, pero por debajo del umbral recomendado (80%).
* Security: 1 issue crítico (High).
* Maintainability: 2 issues menores.


Próximos pasos:

* Corregir el issue de seguridad prioritario.
* Incrementar la cobertura de pruebas unitarias.
* Revisar y resolver los 2 code smells menores.


***

### Auth Service (auth_service)

<img width="1000" height="500" alt="auth" src="https://github.com/user-attachments/assets/34ec115d-3a84-40ae-b6c0-7a8fea09228a" />

Estado: Quality Gate Passed

* Coverage: 49.2% → bajo, requiere refuerzo.
* Security: Sin issues
* Maintainability: 2 issues leves.

Próximos pasos:

* Aumentar la cobertura de pruebas unitarias, especialmente en autenticación y validación.
* Revisar los 2 code smells para mejorar mantenibilidad y legibilidad del código.


***



### Worker Service (worker)

<img width="1000" height="500" alt="worker" src="https://github.com/user-attachments/assets/1e1dcd56-45bb-4fe0-a8c3-d3b66e1e532f" />

Estado: Quality Gate Passed

* Coverage: 83.4% → buen nivel.
* Security: 1 issue crítico.
* Maintainability: 14 issues (mayoría menores).

Próximos pasos:

* Resolver el issue de seguridad de forma prioritaria.
* Clasificar y atender los issues de mantenibilidad de alta y media prioridad.
* Mantener el nivel actual de cobertura.