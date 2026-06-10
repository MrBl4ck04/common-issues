---
category: "APP-ATH"
cvss: "N/A"
---
### Cambio de Contraseña No Requiere Contraseña Actual
Un usuario autenticado en el sitio web {==URL==} puede cambiar su contraseña sin ingresar su contraseña actual. {==OPTION==} Adicionalmente, el usuario no recibe notificación cuando esta acción se lleva a cabo.
#### Impacto: Alto
Un atacante que obtenga acceso temporal a la cuenta de una víctima, por ejemplo si la víctima había dejado su sesión activa en una computadora compartida, podría cambiar la contraseña de la cuenta. {==OPTION==} Los ataques CSRF también pueden utilizarse para cambiar las contraseñas de los usuarios y así comprometer sus cuentas (véase la sección {==XREF==}).
#### Probabilidad: Bajo
Un atacante tendría que obtener acceso a la sesión de un usuario autenticado, o explotar otra vulnerabilidad en el sitio web.
#### Recomendación
Se recomienda requerir que el usuario ingrese su contraseña actual al cambiar su contraseña. Considerar notificar al usuario por correo electrónico cuando se realicen cambios en su configuración de autenticación.
