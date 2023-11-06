Flujo de trabajo en Gitflow para "ABC jobs":

* Inicio: Se inicia el desarrollo en la rama develop.
* Nuevas Características: Para cada nueva característica, se crea una rama `feature/` desde develop.
* Finalización de Característica: Una vez completada, la rama `feature/` se fusiona de nuevo en develop.
* Preparación de Lanzamiento: Cuando se esté listo para un lanzamiento, se crea una rama `release/` desde develop.
* Lanzamiento: Tras finalizar los ajustes finales en la rama `release/`, esta se fusiona en `master`. Luego, se crea una etiqueta con la versión en master.
* Correcciones Urgentes: Si se encuentra un error crítico en producción, se crea una rama `fix/`desde la rama en la que se encontró el error, se soluciona el error, y luego se fusiona en develop (y posiblemente en la rama release/ si aún está activa).