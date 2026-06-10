---
category: "APP-CNF"
cvss: "N/A"
report_on_external_network_test: true
---
### Política Dinámica de Intercambio de Recursos de Origen Cruzado (CORS)
{Los sitios web afectados establecen||El sitio web afectado establece} una política de Intercambio de Recursos de Origen Cruzado (CORS) que permite el acceso desde cualquier origen. Esto se debe a que el valor del encabezado Access-Control-Allow-Origin se genera utilizando el dominio del encabezado Origin, que se establece en las solicitudes realizadas al sitio web. Esto se muestra en la respuesta del sitio web cuando un usuario visita un sitio web controlado por Dionach que realiza una solicitud a la URL a continuación:

{==URL==}
```
Access-Control-Allow-Origin: https://www.1dn.eu
Access-Control-Allow-Credentials: true
```

El encabezado Access-Control-Allow-Origin del sitio web permite que dominios arbitrarios lean las respuestas del sitio web, y el encabezado Access-Control-Allow-Credentials permite realizar estas solicitudes en la sesión autenticada del usuario. Otros sitios web pueden ser capaces de acceder a los recursos del sitio web enviando solicitudes al sitio web desde el navegador del usuario.

Puede encontrarse más información sobre CORS en la siguiente URL:

[https://developer.mozilla.org/en-US/docs/Web/HTTP/CORS]()
#### Impacto: Alto
Un atacante podría crear un sitio de phishing con funcionalidad para hacer que los navegadores de los usuarios se comuniquen tanto con el sitio web del atacante como con el sitio web afectado, y capturar información sensible como {==tokens de actualización de sesión, información de identificación personal y ...==}.
#### Probabilidad: Medio
Esta vulnerabilidad sería rápidamente identificada mediante la inspección de las respuestas HTTP de la aplicación. Se requeriría un elemento de ingeniería social para un ataque de phishing exitoso.
#### Recomendación
Se recomienda eliminar este encabezado si no es explícitamente necesario, o restringir el origen permitido a una lista blanca de dominios. Para más información, consulte el siguiente artículo de OWASP:

[https://cheatsheetseries.owasp.org/cheatsheets/HTML5_Security_Cheat_Sheet.html#cross-origin-resource-sharing]()
