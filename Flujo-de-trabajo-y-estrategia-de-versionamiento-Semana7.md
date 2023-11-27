Flujo de trabajo en Gitflow para "ABC jobs":

* Inicio: Se inicia el desarrollo en la rama develop.
* Nuevas Características: Para cada nueva característica, se crea una rama `feature/` desde develop.
* Finalización de Característica: Una vez completada, la rama `feature/` se fusiona de nuevo en develop.
* Preparación de Lanzamiento: Cuando se esté listo para un lanzamiento, se crea una rama `release/` desde develop.
* Lanzamiento: Tras finalizar los ajustes finales en la rama `release/`, esta se fusiona en `master`. Luego, se crea una etiqueta con la versión en master.
* Correcciones Urgentes: Si se encuentra un error crítico en producción, se crea una rama `fix/`desde la rama en la que se encontró el error, se soluciona el error, y luego se fusiona en develop (y posiblemente en la rama release/ si aún está activa).

No obstante y dado que aun no se realiza el lanzamiento, para el desarrollo de cada nueva funcionalidad y para la corrección de errores o problemas de funcionamiento, se generarán nuevas ramas desde Develop.  Al terminar el desarrollo o corrección y verificar su correcto funcionamiento, dicha rama se fusionará con Develop.

**VERSIONES:**

Estrategia de versionamiento aplicada: **Versiones por número**

Al finalizar cada sprint se generará un tag con un número de versión.

Versionamiento después de terminar Sprint 3:

**APLICACIÓN WEB:**

| **VERSIÓN** | **CONTENIDO**                                            |
|-------------|----------------------------------------------------------|
| 1.0.0       | Login                                                    |
|             | Logout                                                   |
|             | Creación de usuarios de tipo candidato                   |
|             | Creación de usuarios de tipo empresa                     |
|             | Edición de candidatos                                    |
|             | Edición de empresas                                      |
|             | Modificación de estado de disponibilidad de un candidato |
|             | Visualización de currículo de candidatos                 |
|             | Eliminación del perfil de un candidato                   |
| 1.0.1       | Creación de proyectos por parte de una empresa           |
|             | Visualización de proyectos creados por una empresa       |
|             | Generación de listado de candidatos sugeridos            |
|             | Visualización de listado de candidatos sugeridos con filtros       |
|             | Visualización de listado de candidatos preseleccionados  |
|             | Visualización del detalle de un candidato                |
|             | Autenticación con servicio de GCP                        |
|1.0.2        |Internacionalización de la plataforma de servicios        |
|             | Programación de entrevistas con candidatos               |
|             | Consultar detalle de las entrevistas                     |
|             | Consultar detalle de las entrevistas presentadas por un candidato para las diferentes empresas y perfiles|
|             | Navegar por la plataforma a través del menú de usuario   |
|             | Crear equipos de trabajo.                                |
|             | Seleccionar a un candidato para un proyecto              |
|             | Agregar un candidato a un equipo de trabajo              |
|             | Registrar resultados de pruebas realizadas a candidatos para un perfil|
|             | Consultar los resultados de las pruebas realizadas a un candidato para un perfil|
|             | Consultar los resultados de las pruebas realizadas por un candidato para las diferentes empresas y perfiles|
|             | Consultar detalle de las entrevistas                     |
|             | Evaluar desempeño de recurso contratado                  |







**APLICACIÓN MÓVIL:**

| **VERSIÓN** | **CONTENIDO**                           |
|-------------|-----------------------------------------|
| 1.0.0       | Login                                   |
|             | Logout                                  |
|             | Creación de usuarios de tipo candidato  |
|             | Creación de usuarios de tipo empresa    |
|             | Establecer disponibilidad de candidato  |
|             | Borrar información de candidato         |
|1.0.2        | Programación de entrevistas con candidatos|
|             | Visualización de detalle de entrevistas |
|             | Consultar resultados de entrevistas presentadas por un candidato|
|             | Seleccionar candidato para un proyecto  |
|             | Evaluar desempeño de recurso contratado |
