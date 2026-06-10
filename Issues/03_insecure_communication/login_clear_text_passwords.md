---
category: "APP-DAT"
cvss: "6.5"
---
### Contraseñas en Texto Claro en el Inicio de Sesión
El portal web afectado{s||} listado anteriormente, encontrado en la red interna, {utilizan||utiliza} HTTP en texto claro para la comunicación entre el navegador web y el servidor web. Estos se listan a continuación. Esto significa que el sitio{s transmiten||s transmite} todos los nombres de usuario, contraseñas, información sensible y sesiones de usuario a través de la red en texto claro.

{==URLs==}
#### Impacto: Alto
Un atacante puede interceptar información sensible de la red local para comprometer cuentas de usuario y realizar acciones arbitrarias en su nombre.
#### Probabilidad: Bajo
Un atacante necesitará estar en la misma red local que alguien que utilice el sitio web, o tener control de un dispositivo intermedio, para interceptar la información sensible. Este es un ataque sencillo en una red inalámbrica abierta o compartida.
#### Recomendación
Se recomienda aplicar cifrado mediante HTTPS con un certificado digital firmado por una Autoridad Certificadora de confianza y deshabilitar cualquier comunicación en texto claro sobre HTTP.
