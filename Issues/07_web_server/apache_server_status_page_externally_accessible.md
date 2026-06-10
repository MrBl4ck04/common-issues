---
category: "APP-CNF"
cvss: "5.3"
---
### Página de Estado del Servidor Apache Accesible Externamente
{El sitio web a continuación expone||Los sitios web a continuación exponen} información sobre su estado. Es posible obtener una visión general de la actividad y el rendimiento del servidor web Apache remoto solicitando {la URL||las URLs} a continuación. Esta información incluye datos como {==direcciones IP de clientes actuales, URLs solicitadas, número de solicitudes inactivas y en servicio, y utilización de CPU==}.

{==URL(s) + screenshot==}
#### Impacto: Medio
Se expone información innecesaria del sistema, incluyendo {==las direcciones IP de los usuarios del sitio web y las URLs que solicitan==}.{==OPTION (bumps up to medium impact)==} Esto puede incluir {==credenciales o cookies de sesión==} de los usuarios (ver sección {==XREF creds/cookies in URL==}).
#### Probabilidad: Medio
{Estas páginas son||Esta página es} fáciles de descubrir y pueden encontrarse adivinando rutas comunes del sitio web o utilizando una herramienta de escaneo de sitios web.
#### Recomendación
Actualizar la configuración de Apache para deshabilitar "mod_status" o asegurarse de que el control de acceso esté correctamente implementado para evitar el acceso innecesario a {estas páginas||esta página}. Para más información, consultar la siguiente URL:

{==OPTION Apache 2.2==}[https://httpd.apache.org/docs/2.2/mod/mod_status.html]()
{==OPTION Apache 2.4==}[https://httpd.apache.org/docs/2.4/mod/mod_status.html]()
