---
category: "APP-ATH"
cvss: "8.8"
report_on_external_network_test: true
---
### Inyección a través del Encabezado HTTP Host (Host Header Injection)
La aplicación web utiliza el valor del encabezado HTTP `Host` para generar URLs absolutas en correos electrónicos de restablecimiento de contraseña u otras comunicaciones enviadas a los usuarios. Un atacante podría enviar una solicitud de restablecimiento de contraseña con un encabezado `Host` manipulado apuntando a un servidor bajo su control. Si la víctima hace clic en el enlace de restablecimiento recibido, el token de restablecimiento es transmitido al servidor del atacante, permitiendo el acceso completo a la cuenta de la víctima.

{==PROOF OF CONCEPT - Describe the Host header value used and the URL received by the victim==}
#### Impacto: Alto
Un atacante podría tomar control de cuentas de usuario arbitrarias sin conocer sus credenciales, mediante el envío de solicitudes de restablecimiento de contraseña con un encabezado `Host` manipulado. Dependiendo del nivel de privilegios de las cuentas comprometidas, esto podría derivar en acceso no autorizado a datos sensibles, suplantación de identidad o escalación de privilegios dentro de la aplicación.
#### Probabilidad: Alto
La vulnerabilidad es explotable de forma remota sin autenticación previa. El escenario de ataque es sencillo: requiere únicamente conocer el nombre de usuario o dirección de correo electrónico de la víctima. Herramientas como Burp Suite permiten manipular el encabezado `Host` de manera trivial.
#### Recomendación
Se recomienda configurar explícitamente el dominio o URL base de la aplicación en la configuración del servidor o del framework, evitando el uso del encabezado `Host` de la solicitud entrante para la generación de enlaces. Si se requiere construir URLs dinámicamente, validar el encabezado `Host` contra una lista blanca de dominios permitidos antes de utilizarlo.

Véase el siguiente artículo de PortSwigger para más información:

[https://portswigger.net/web-security/host-header]()
