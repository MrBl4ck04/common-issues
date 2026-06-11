---
category: "APP-ATH"
cvss: "6.4"
report_on_external_network_test: true
---
### Bearer Token No Expira al Cierre de Sesión
Tras cerrar la sesión del usuario, el Bearer Token de la API permanece válido y permite seguir realizando consultas como si la sesión continuara activa. Como prueba de concepto, se cerró una sesión activa y, posteriormente, se continuaron ejecutando solicitudes a la API, obteniendo respuestas correctas y acceso a los datos del usuario.

{==Evidencia del request exitoso con token post-logout==}
#### Impacto: Medio
Un atacante que conozca u obtenga el token podría mantener control sobre la cuenta y acceder a datos o realizar acciones en nombre del usuario incluso después de que este haya cerrado sesión. Esto es especialmente riesgoso en dispositivos compartidos o si el token fue capturado mediante robo de cookies, ingeniería social o acceso a un dispositivo comprometido.
#### Probabilidad: Medio
Para explotar esta condición, el atacante debe obtener el token previo al cierre de sesión (por ejemplo, mediante robo de cookies, ingeniería social o un dispositivo comprometido).
#### Recomendación
Se recomienda revisar el procedimiento de la función de "Cierre de sesión", implementando la invalidación inmediata del Bearer Token en el servidor al momento del logout. El token debe ser añadido a una lista de revocación o eliminado del almacenamiento del servidor, de manera que cualquier solicitud posterior con ese token sea rechazada. Para realizar consultas a la API, se debe requerir siempre un Bearer Token activo y válido.
