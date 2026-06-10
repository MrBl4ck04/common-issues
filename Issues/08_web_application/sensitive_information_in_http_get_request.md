---
category: "APP-ATH"
cvss: "5.4"
---
### Información Sensible en Solicitud HTTP GET
{==Datos de autenticación/token OAuth/token CSRF/identificadores de sesión==} del sitio web afectado se transmiten como parte de una solicitud GET, lo que significa que forman parte de la cadena de consulta de una URL. Esto implica que la información quedará registrada en los logs del servidor web y en el historial del navegador.

{==XREF_URL_EXAMPLES==}

La siguiente página proporciona más información:

[https://cwe.mitre.org/data/definitions/598.html]()
#### Impacto: Alto
{==Los datos de autenticación==} serán almacenados en los logs del servidor web y en el historial del navegador y, por tanto, quedan expuestos a personas que no son usuarios del sitio web.
#### Probabilidad: Bajo
Obtener estos datos requeriría acceso a los logs del servidor web o al historial del navegador.{==OPTION==} Las URLs podrían transmitirse a otros sitios web a través de encabezados Referer.{==OPTION OAuth IF NOT SHORT-LIVED AND SINGLE USE==} El código de autorización en la solicitud puede ser reutilizado una vez que el usuario haya accedido a la URL.
#### Recomendación
Se recomienda enviar la información sensible como parte de una solicitud POST {==OPTION IF HTTP==} y forzar las comunicaciones cifradas mediante HTTPS (véase la sección {==XREF==}).{==OPTION OAuth==} Véase el siguiente RFC para los requisitos de autenticación de OAuth 2.0:

[https://www.rfc-editor.org/rfc/rfc6749.html#section-3.2]()
