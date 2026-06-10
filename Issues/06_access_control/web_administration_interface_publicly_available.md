---
category: "APP-CNF"
cvss: "N/A"
report_on_external_network_test: true
---
### Interfaz de Administración Web Disponible Públicamente
{Las páginas de inicio de sesión administrativo están||La página de inicio de sesión administrativo está} disponible{||s} públicamente en {los sitios afectados||el sitio afectado} a través de {las siguientes URLs||la siguiente URL}:

{==URL==}

{==SCREENSHOT==}
#### Impacto: Medio
Un atacante que logre obtener credenciales válidas, por ejemplo mediante ingeniería social o un ataque de fuerza bruta, podría tomar el control administrativo del sitio web.
#### Probabilidad: Bajo
{==OPTION==} Esta es la página administrativa predeterminada para {==SOFTWARE==} {==OR==} Esta página sería identificada rápidamente. Sin embargo, un atacante requeriría credenciales válidas para poder continuar. Se requeriría otra vulnerabilidad, como credenciales administrativas débiles o una falla de software, para explotar este problema. {==OPTION==} Durante las pruebas, no se encontraron credenciales débiles.

{==OPTION==} El sitio web cuenta con controles de seguridad adicionales, incluyendo CAPTCHA y bloqueo de cuentas, lo que reduciría la posibilidad de un ataque de fuerza bruta exitoso contra las credenciales administrativas.
#### Recomendación
Se recomienda restringir el acceso a este servicio mediante la inclusión en lista blanca de direcciones IP específicas y de confianza que se utilizan para la administración del sitio.

{==OPTION==} Como mínimo, asegurarse de que el bloqueo de cuentas esté implementado como defensa contra ataques de adivinanza de contraseñas y que las cuentas administrativas utilicen contraseñas fuertes y complejas que cumplan con las políticas de contraseñas de {==CLIENT==}. {==OPTION IF known not to be in place, XREF to related policies==}

{==OPTION==} Tenga en cuenta que contar con una interfaz de administración web en el mismo dominio que el sitio web puede permitir que cualquier vulnerabilidad de cross-site scripting en el sitio web administrado sea utilizada para atacar a un administrador del sitio web y realizar acciones en la interfaz de administración en su nombre (véase la sección {==XREF==}).
