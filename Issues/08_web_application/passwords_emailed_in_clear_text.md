---
category: "APP-ATH"
cvss: "6.5"
---
### Contraseñas Enviadas por Correo en Texto Claro
Al registrar una cuenta en {==URL==}, el sitio web envía al usuario un correo electrónico que contiene su contraseña en texto claro, como se muestra a continuación. {==OPTION==} No se requiere que el usuario cambie esta contraseña generada tras iniciar sesión por primera vez. {==OPTION==} Aunque se requiere que el usuario cambie esta contraseña generada tras iniciar sesión por primera vez, el sitio web permite utilizar la misma contraseña generada como nueva contraseña.

{==IMG==}

{==OPTION==} Adicionalmente, cuando un usuario restablece su contraseña, se le envía una nueva contraseña por correo en texto claro, {==OPTION==} sin que se le requiera cambiarla.
#### Impacto: Alto
Un atacante que obtenga acceso al correo electrónico del usuario podría acceder a su cuenta en {==WEBSITE==} sin que el usuario sea notificado.
#### Probabilidad: Bajo
Un atacante necesitaría obtener acceso al correo electrónico del usuario para explotar este problema. {==OPTION==} Dado que las contraseñas son generadas aleatoriamente por el sitio web, la mayoría de los usuarios las cambiarían.
#### Recomendación
Se recomienda no incluir contraseñas en los correos electrónicos enviados a los usuarios, incluidas las contraseñas de recuperación. Cuando un usuario olvide su contraseña y solicite restablecerla, se debe enviar un enlace temporal de un solo uso que, al ser seguido, presente una solicitud para ingresar una nueva contraseña. Si el enlace no se utiliza dentro de un período de tiempo determinado, por ejemplo 10 minutos, debe expirar y no poder ser utilizado. Si no se usa, la contraseña original permanece sin cambios, evitando así denegación de servicio o inconvenientes al usuario final en caso de que un tercero solicite el restablecimiento de su cuenta.
