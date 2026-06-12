---
category: "APP-INJ"
cvss: "7.5"
report_on_external_network_test: true
---
### Inclusión Local de Archivos (Local File Inclusion — LFI)
La aplicación web permite a un atacante manipular parámetros de entrada para incluir o leer archivos arbitrarios del sistema de archivos del servidor. Se identificó que el parámetro {==PARAMETERNAME==} en el endpoint {==ENDPOINT==} acepta rutas de archivo sin validación suficiente, permitiendo a un atacante utilizar técnicas de directory traversal (`../`) para acceder a archivos fuera del directorio permitido.

{==PROOF OF CONCEPT - Include HTTP request with traversal payload and server response showing file contents (e.g., /etc/passwd or web.config)==}
#### Impacto: Alto
Un atacante podría leer archivos sensibles del sistema, como archivos de configuración de la aplicación con credenciales de bases de datos, claves privadas SSH, archivos de contraseñas del sistema operativo (`/etc/passwd`, `/etc/shadow`) o código fuente de la aplicación. En configuraciones específicas del servidor, la LFI puede escalar a ejecución remota de código mediante la inclusión de archivos de log envenenados o recursos remotos (RFI).
#### Probabilidad: Alto
La explotación de LFI es sencilla con herramientas como Burp Suite o mediante manipulación manual de parámetros. Existen múltiples payloads de directory traversal bien documentados que eluden filtros básicos de seguridad. La vulnerabilidad puede ser detectada por escáneres automáticos de seguridad web.
#### Recomendación
Se recomienda no utilizar parámetros controlados por el usuario para construir rutas de archivos. Si la funcionalidad lo requiere, implementar una lista blanca estricta de archivos o directorios permitidos, sin permitir secuencias de directory traversal. Utilizar identificadores indirectos (como índices numéricos) en lugar de nombres de archivo directos en los parámetros. Configurar el servidor web y la aplicación con el mínimo de permisos necesarios para limitar el impacto de una LFI exitosa.
