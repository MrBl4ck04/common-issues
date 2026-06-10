---
category: "APP-INJ"
cvss: "{==TBC==}"
report_on_external_network_test: true
---
### Server-Side Request Forgery (SSRF)
La funcionalidad "{==FUNCTIONALITY==}" del sitio web afectado es vulnerable a server-side request forgery (SSRF), lo que permite a un atacante realizar solicitudes {==HTTP/OTHER_PROTOCOL==} arbitrarias como la cuenta de servicio que ejecuta el servidor web.

En el siguiente ejemplo, {==EXPLAIN CONTEXT e.g. reach endpoints that are designed to only be available internally (admin panels/APIs), obtain credentials used to..., port scan other internal systems, etc.==}.

{==OPTION LOCAL FILE INCLUSION==} También fue posible leer archivos locales del servidor. {==EXPLANATION: The "TAG" HTML tag was used to load the local "LOCAL_FILE" file by EXPLAIN_YOUR_METHOD, as shown in the following example:==}

{==ADD POC==}
#### Impacto: Medio
Un atacante podría ejecutar acciones maliciosas como el servidor web para {==leer archivos arbitrarios en el servidor web, incluyendo archivos de configuración que contienen información sensible/acceder a sistemas alojados internamente/realizar solicitudes fuera de banda a sistemas arbitrarios/etc.==}. {==OPTION REDUCE IMPACT==} Sin embargo, no se divulgó información sensible.
#### Probabilidad: Medio
Las vulnerabilidades SSRF son comúnmente buscadas por atacantes, ya que podrían proporcionar acceso a recursos internos. {==OPTION LIMITATIONS==} Sin embargo, un atacante necesitaría {==estar autenticado y tener asignado el rol adecuado==} para explotar esta vulnerabilidad.
#### Recomendación
Se recomienda sanear y validar todos los datos de entrada proporcionados por el cliente para garantizar que solo se envíen caracteres permitidos. Cuando se permita a los usuarios enviar URLs o dominios al sitio web, restringir las entradas a dominios incluidos en una lista de permitidos. Esto debe aplicarse mediante controles del lado del servidor. Véase la siguiente URL para conceptos de alto nivel:

[https://cheatsheetseries.owasp.org/cheatsheets/Server_Side_Request_Forgery_Prevention_Cheat_Sheet.html#available-protections]()

{==OPTION DOCUMENT GENERATION==} Adicionalmente, revisar la documentación del proveedor para la librería {==pdf|docx|excel==} para asegurarse de que las URLs, rutas de archivos y otras referencias a contenido externo no sean procesadas.
