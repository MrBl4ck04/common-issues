---
category: "PRV"
cvss: "TBA"
---
### Control de Acceso Inconsistente e Inadecuado a Nivel de Sitio en SharePoint
La inspección de los sitios de SharePoint reveló que el control de acceso a nivel de sitio no se aplica de forma consistente y, en algunos casos, usuarios que potencialmente no deberían tener acceso pueden leer datos sensibles, como contraseñas en texto claro.

Los siguientes sitios activos presentan permisos a nivel de sitio potencialmente excesivos, en el sentido de que {==everyone except external users==} puede acceder a los datos almacenados en ellos:

{== * SITES LIST==}

{==ADD EXAMPLES WITH SCREENSHOTS==}
#### Impacto: Alto
Un atacante o usuario malicioso que haya obtenido acceso a los sitios de SharePoint podría acceder a información potencialmente sensible, {==such as passwords and various infrastructure keys.==}
#### Probabilidad: Bajo
La funcionalidad de búsqueda integrada facilita la identificación de archivos o carpetas con permisos mal configurados que contengan información sensible. Sin embargo, un atacante tendría que explotar una vulnerabilidad en SharePoint o realizar ingeniería social sobre un usuario para obtener acceso a una cuenta.
#### Recomendación
Se recomienda realizar revisiones periódicas del control de acceso y eliminar cualquier privilegio innecesario o contenido inapropiado. Las revisiones de control de acceso pueden realizarse mediante la funcionalidad "Permisos del sitio" en la sección de configuración del sitio en SharePoint. El control de acceso también puede revisarse iniciando sesión en el sitio web como un usuario del rol revisado y seleccionando "Contenido del sitio" en el menú de configuración para ver todo el contenido accesible, o buscando páginas restringidas conocidas mediante la función de búsqueda.
