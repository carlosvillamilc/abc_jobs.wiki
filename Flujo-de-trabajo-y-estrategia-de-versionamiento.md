## GitFlow base


A continuación se propone el flujo de trabajo base para el desarrollo del proyecto del curso, teniendo en cuenta que se solicita en la semana 1 el flujo a utilizar y la estrategia de versionamiento.

### Repositorio
---

|Nombre   |Ubicación (url/directorio)   |Propósito   |
|---|---|---|
|  Backend-Grupo3 | https://github.com/carlosvillamilc/abc_jobs  | Repositorio para colaboración del proyecto   |

### Ramas
---
  
|Nombre rama   |Propósito   |
|---|---|
|master   | Esta rama contiene el paquete de funcionalidades a entregar en cada Sprint.   |
|release   | Esta rama contiene el paquete de funcionalidades listas para ser entregadas, aunque­ se pueden realizar ajustes menores a la funcionalidad, pruebas o documentación de código.   |
|develop   | En esta rama se integran los cambios desarrollados en cada feature. |
|Features   | Cada rama feature contiene la implementación de una funcionalidad o historia de usuario. |
|fix  | Cada rama fix contiene los arreglos necesarios una vez el código se una, con el fin de que no presente problemas. |

### Flujo
---

![Diagrama sin título drawio](https://user-images.githubusercontent.com/98656753/187050831-2e9f9415-9e7c-491e-b723-d2fb480b0cb8.png)

  
### Estrategia de versionamiento
---
Flujo de trabajo en Gitflow para "ABC jobs":

* Inicio: Se inicia el desarrollo en la rama develop.
* Nuevas Características: Para cada nueva característica, se crea una rama `feature/` desde develop.
* Finalización de Característica: Una vez completada, la rama `feature/` se fusiona de nuevo en develop.
* Preparación de Lanzamiento: Cuando se esté listo para un lanzamiento, se crea una rama `release/` desde develop.
* Lanzamiento: Tras finalizar los ajustes finales en la rama `release/`, esta se fusiona en `master`. Luego, se crea una etiqueta con la versión en master.
* Correcciones Urgentes: Si se encuentra un error crítico en producción, se crea una rama `fix/`desde la rama en la que se encontró el error, se soluciona el error, y luego se fusiona en develop (y posiblemente en la rama release/ si aún está activa).

Se llegan a los acuerdos pertinentes para el desarrollo, y se documentan a continuación.

|Acción   |Quién   |Cuando   |Donde   |
|---|---|---|---|
|Creacion de rama feature|Persona asignada a desarrollar la HU|En el inicio del desarrollo de la HU|En el repositorio principal del proyecto|
|Realizar commit a la rama feature|Persona asignada a desarrollar la HU|Cada vez que haya una modificación|En el repositorio principal del proyecto|
|Merge a develop|Persona asignada a desarrollar la HU|Una vez finalizado el feature y esten listas las pruebas de la funcionalidad|En el repositorio principal del proyecto|
|Creacion y merge rama release|Equipo|Una vez finalizadas todas las HUs de un sprint|En el repositorio principal del proyecto|
|Merge rama master/main|Equipo|Una vez aprobados los pull request|En el repositorio principal del proyecto|
|Creacion rama hotfix|Persona que identifico un bug y fue asignado a su resolucion|Cuando se encuentre un bug y se deba resolver|En el repositorio principal del proyecto|