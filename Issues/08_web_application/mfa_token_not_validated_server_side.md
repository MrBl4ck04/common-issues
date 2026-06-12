---
category: "APP-ATH"
cvss: "8.8"
report_on_external_network_test: true
---
### Token de MFA No Validado en el Servidor (Bypass de Autenticación Multifactor)
El mecanismo de autenticación multifactor (MFA) de la aplicación no realiza una validación correcta del token OTP en el servidor. Se identificó que es posible bypassear el segundo factor de autenticación mediante {==omisión del parámetro MFA en la solicitud / manipulación del código de respuesta HTTP / reutilización de tokens ya utilizados / aceptación de cualquier token de 6 dígitos==}, permitiendo acceder a cuentas protegidas con MFA sin poseer el dispositivo o aplicación autenticadora del usuario.

{==PROOF OF CONCEPT - Include HTTP request/response demonstrating MFA bypass==}
#### Impacto: Alto
Un atacante que conozca o haya obtenido las credenciales de un usuario (por ejemplo, mediante phishing, reutilización de contraseñas o volcado de credenciales) podría bypassear el segundo factor de autenticación y acceder completamente a la cuenta de la víctima. Esto anula completamente la protección que MFA debería proporcionar contra el compromiso de credenciales.
#### Probabilidad: Alto
Una vez que el atacante posee las credenciales del usuario, el bypass de MFA es directo y requiere únicamente la modificación de la solicitud HTTP mediante herramientas como Burp Suite. La explotación no requiere interacción del usuario ni acceso físico a su dispositivo de autenticación.
#### Recomendación
Se recomienda implementar la validación del token MFA de forma estricta y exclusivamente en el servidor. El servidor debe rechazar cualquier solicitud de autenticación que no incluya un token MFA válido y no expirado. Los tokens OTP deben ser de uso único (invalidarse tras la primera validación) y tener un tiempo de expiración corto (máximo 30 segundos para TOTP). Realizar pruebas de seguridad específicas sobre el flujo de autenticación para verificar que el bypass no es posible mediante ninguna manipulación de parámetros.
