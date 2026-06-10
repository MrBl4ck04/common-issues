---
category: "APP-CNF"
cvss: "9.1"
---
### El Administrador del Sitio Web Permite Subir Archivos de Script
Los administradores del sitio web gestionan el sitio en {==URL==}. Esta sección debería permitir únicamente la carga de documentos e imágenes; sin embargo, no existe ninguna restricción sobre el tipo de archivo que puede subirse. Esto significa que se pueden subir archivos de script y ejecutarlos en el contexto del servidor web, como se muestra en el siguiente ejemplo:

{==PoC==}
#### Impacto: Medio
Alguien que obtenga acceso a la sección de administración puede subir archivos de script como {==CFM==} y {==ASP==}, y obtener acceso al sistema operativo en el servidor web. Un atacante podría entonces acceder a {==otros sitios web y bases de datos==} en el servidor web.
#### Probabilidad: Bajo
Un atacante necesitaría obtener acceso autenticado a la sección de administración previamente.
#### Recomendación
Se recomienda restringir la carga de archivos a ciertas extensiones, por ejemplo solo documentos e imágenes. No se debe permitir la ejecución de scripts en los directorios de documentos, eliminando dicho permiso en {==IIS==}.
