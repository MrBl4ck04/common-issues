---
category: "APP-CNF"
cvss: "6.4"
report_on_external_network_test: true
---
### Enumeración de Usuarios Mediante Bypass de CAPTCHA
Es posible enumerar usuarios válidos en la aplicación web mediante la funcionalidad de "Olvidé mi contraseña", a pesar de que se implementa un CAPTCHA. Al comparar la respuesta del servidor entre solicitudes de recuperación de contraseña con un usuario válido y un usuario inválido, se obtienen mensajes diferentes que permiten identificar la existencia del usuario. Adicionalmente, se determinó que el CAPTCHA puede ser omitido durante este proceso.

{==Evidencia del comportamiento diferenciado entre usuarios válidos e inválidos==}
#### Impacto: Medio
Un atacante podría enumerar los usuarios del portal web e intentar adivinar las credenciales o realizar ataques dirigidos. Aunque el formulario de login sí verifica correctamente el CAPTCHA, la funcionalidad de recuperación de contraseña no aplica la misma protección.
#### Probabilidad: Medio
Un atacante podría utilizar una herramienta automática usando nombres de usuario aleatorios o un diccionario de nombres contra la funcionalidad para obtener usuarios válidos.
#### Recomendación
- Verificar y aplicar correctamente el CAPTCHA durante la solicitud de la funcionalidad "Olvidé mi contraseña", incluyendo una cookie o elemento de verificación que sea requerido antes de permitir la consulta del nombre de usuario.
- Modificar los mensajes de respuesta para que sean genéricos, sin evidenciar si un usuario existe o no. Por ejemplo, mostrar siempre el mensaje "Si el correo ingresado está registrado, recibirás instrucciones por correo electrónico" independientemente de si el usuario existe.
- Implementar rate limiting para limitar el número de solicitudes por IP o sesión.
