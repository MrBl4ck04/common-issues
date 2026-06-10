---
category: "APP-DAT"
cvss: "6.5"
---
### Contraseñas en Texto Claro y Datos Personales en el Sitio Web
El sitio web afectado{s||} {==(HTTP ONLY) utiliza | (HTTP/HTTPS) permite ==} HTTP en texto claro para la comunicación entre el navegador web y el servidor web. Esto significa que el sitio{||s} {==(HTTP/HTTPS) puede ==} {transmitir||transmite} todos los nombres de usuario, contraseñas, información sensible y sesiones de usuario a través de la red en texto claro.
#### Impacto: Alto
Un atacante puede interceptar credenciales de usuario y otra información sensible de la red local para comprometer cuentas de usuario y realizar acciones arbitrarias en su nombre, o recopilar información de identificación personal (PII).
#### Probabilidad: Bajo
Un atacante necesitará estar en la misma red local que alguien que utilice el sitio web{||s} o tener control de un dispositivo intermedio para interceptar la información sensible. Este es un ataque sencillo en una red inalámbrica abierta o compartida.
#### Recomendación
{==OPTION ONLY HTTP==}Se recomienda aplicar cifrado mediante HTTPS con un certificado digital firmado por una Autoridad Certificadora de confianza y deshabilitar cualquier comunicación en texto claro sobre HTTP. Alternativamente, redirigir todo el tráfico HTTP a HTTPS y utilizar el encabezado HSTS con precarga en el navegador para que los navegadores actualicen las solicitudes inseguras, como se detalla en la sección {==XREF_HSTS==}.
{==OPTION HTTP/HTTPS==}Se recomienda deshabilitar cualquier comunicación en texto claro sobre HTTP. Alternativamente, redirigir todo el tráfico HTTP a HTTPS y utilizar el encabezado HSTS con precarga en el navegador para que los navegadores actualicen las solicitudes inseguras, como se detalla en la sección {==XREF_HSTS==}.
