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

## Estado por servicio (espacio para evidencias y próximos pasos)

Agrega aquí una captura por servicio (imagen del tablero de Sonar o panel de calidad). Debajo de cada imagen, describe observaciones y acciones siguientes.

### API Service (core)

![API Service - Sonar Status](./docs/sonar/api-service.png)

- Observaciones:
  - 
- Próximos pasos:
  - 

### Auth Service (auth_service)

![Auth Service - Sonar Status](./docs/sonar/auth-service.png)

- Observaciones:
  - 
- Próximos pasos:
  - 

### Worker Service (worker)

![Worker Service - Sonar Status](./docs/sonar/worker-service.png)

- Observaciones:
  - 
- Próximos pasos:
  - 

***
