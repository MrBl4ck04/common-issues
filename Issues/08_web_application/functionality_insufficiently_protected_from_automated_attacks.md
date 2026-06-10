---
category: "APP-ATH"
cvss: "5.3"
---
### Funcionalidad Insuficientemente Protegida contra Ataques Automatizados
{Las||La} {==OPTION: páginas/formularios/endpoints de API de Registro/Inicio de sesión/Restablecimiento de contraseña/Newsletter/Contacto/Enviar a amigo (SOLO ENDPOINTS NO AUTENTICADOS)==} a continuación {permiten||permite} a un atacante realizar múltiples envíos mediante scripts.

{==OPTION API==}Tenga en cuenta que durante el curso de las pruebas no pareció existir un mecanismo de limitación de velocidad; sin embargo, no se realizaron pruebas de denegación de servicio ni pruebas de estrés exhaustivas.
{==URL==}
#### Impacto: Medio
{==OPTION REGISTRATION/CONTACT/SIGNUP FORMS==}Un atacante puede escribir un script que envíe un gran número de solicitudes que podrían saturar la {==aplicación web, las APIs==} y causar una denegación de servicio. {==OPTION==} El departamento que procesa estas solicitudes puede recibir miles de correos electrónicos y no ser capaz de identificar y responder a las legítimas.{==OPTION==} La falta de dichas protecciones podría ayudar a los atacantes a explotar otras vulnerabilidades de manera automatizada, como el {==XREF_Example_Issue==}, {==o para llevar a cabo un ataque de fuerza bruta contra cuentas de usuario==}.
#### Probabilidad: Bajo
Un script simple o una herramienta prediseñada podría utilizarse para llevar a cabo este ataque. Sin embargo, un atacante necesitaría estar motivado para atacar a {==CLIENTNAME==} de esta manera.
#### Recomendación
Se recomienda revisar la funcionalidad identificada junto con los requisitos de negocio actuales e implementar protecciones contra ataques automatizados donde sea posible. Para formularios web o APIs, considerar el uso de un mecanismo CAPTCHA eficaz. Una posible solución es el software reCAPTCHA de Google, disponible en la siguiente URL:

[https://cloud.google.com/security/products/recaptcha]()

{==OPTION: If APIs==}Alternativamente, investigar la posibilidad de implementar un mecanismo de limitación de velocidad para esta funcionalidad con el fin de obstaculizar a los atacantes. Esto debe realizarse con controles del lado del servidor y podría devolver un código de error "429 - Too Many Requests", por ejemplo.

Finalmente, tenga en cuenta que los mecanismos de protección sugeridos sirven como elemento disuasorio y dificultan los ataques. Sin embargo, los atacantes determinados aún pueden eludir esas protecciones{==, por ejemplo resolviendo automáticamente los CAPTCHAs mediante técnicas sofisticadas o utilizando servicios de resolución de CAPTCHA, o distribuyendo las solicitudes generadas a través de múltiples IPs y proxies.==}
