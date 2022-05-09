## Funcionalidades  y escenarios de prueba :


|Cód|Funcionalidad|
|---|-------------|
|FN01|	Login|
|FN02|	Crear Post|
|FN03|	Editar Post|
|FN04|	Eliminar Post|
|FN05|	Crecion de Tags|
|FN06|	Edicion de Tags|
|FN07|	Eliminacion de Tags|
|FN08|	Crear Pages|
|FN09|	Listado de Posts Publicados|
|FN10|	Listado de Posts En borrador|
|FN11|	Listado de Posts programados|
|FN12|	Listado de Pages|
|FN13|	Eliminar Pagina|
|FN14|	Invitar Staff|

| Escenarios E2E ejecutados|
|--------------------------|
|Login de usuario en el sistema - Creación de Post en estado publicado - Validar que el post aparezca en la bandeja de publicados
|Retornar a página de dashboard - Creación de Post en estado borrador - Validar que el post aparezca en la bandeja de borradores|
|Retornar a página de dashboard - Edición del cuerpo del Post - Validación de cambios aplicados en la página del blog|
|Retornar a página de dashboard - Eliminación de Post en estado publicado - Validar que el post no aparezca en el listado de post publicados|
|Retornar a página de dashboard - Creación de Post sin título en estado publicado - Validar que el post aparezca en el listado de post| publicados con titulo (untitled)|
|Retornar a página de dashboard - Edición de Post en estado publicado borrando el título - Validar que el post aparezca en el listado de post publicados con titulo (untitled)|
|Retornar a página de dashboard - Creación de Post en estado programado - Validar que el post aparezca en la bandeja de programados|
|Retornar a página de dashboard - Creación de Tag - Validar que el nuevo Tag aparezca en la lista de tags|
|Retornar a página de dashboard - Intento de Creación de Tag sin Nombre - Validar que el sistema emita error|
|Retornar a página de dashboard - Crear tag con color - Validar que quede guardado el color en la información de tag|
|Retornar a página de dashboard - Crear tag con color erroneo - El sistema toma captura de pantalla de error de color|
|Retornar a página de dashboard - Edición de Nombre Tag - El sistema toma captura de pantalla de que el nombre fue cambiado|
|Retornar a página de dashboard - Edición de Tag quitando el nombre - El sistema toma captura de pantalla de error de nombre|
|Retornar a página de dashboard - Edición de Tag indicando un color erroneo - El sistema toma captura de pantalla de error de color|
|Retornar a página de dashboard - Eliminación de Tag - Volver a listado de tags - El sistema toma captura de pantalla de que el tag desaparece de la lista de tags|
|Retornar a página de dashboard - Crear Page en estado Publicado - Validar que aparezca con el estado publicado en el listado de Pages|
|Retornar a página de dashboard - Crear Page en estado Programado - Validar que aparezca con el estado programado en el listado de Pages|
|Retornar a página de dashboard - Eliminar Page en estado Programada - Validar que NO aparezca en el listado de Pages|
|Retornar a página de dashboard - Intentar Invitar Staff sin correo electrónico - Validar que el sistema genere error.|
|Retornar a página de dashboard - Intentar Invitar Staff con correo electrónico erroneo - Validar que el sistema genere error de correo erroneo.|

|Herramienta| Ventajas | Desventajas |
|----------|--------|------------|
|Kraken  |  Usa lenguaje de alto nivel    | No tiene interfaz gráfica   |
||| Poca documentación  |
|Cypress | Tiene interfaz gráfica   |           |
||Fácil de instalar ||
||Usa Hooks de mocha, lo que facilita la escritura de las pruebas ||
||Tiene herramientas para ubicar los selectores ||

