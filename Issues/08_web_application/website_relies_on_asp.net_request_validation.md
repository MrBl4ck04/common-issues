---
category: "APP-XSS"
cvss: "N/A"
---
### El Sitio Web Depende de la Validación de Solicitudes de ASP.NET
El sitio web afectado{s||} rel{ies||y} en la validación de solicitudes de ASP.NET para prevenir ataques de cross-site scripting. Fue posible explotar una vulnerabilidad en la Validación de Solicitudes de ASP.NET e Internet Explorer 9 para inyectar scripts maliciosos y lanzar un ataque de cross-site scripting almacenado contra los usuarios del sitio web (véase la sección {==XREFXss==}).

Las directrices de seguridad de Microsoft ASP.NET establecen que la validación de solicitudes no debe considerarse como el único medio para evitar vulnerabilidades de validación de entrada.
#### Impacto: Alto
Aunque la validación de solicitudes es efectiva para bloquear muchas formas comunes de cross-site scripting, un atacante podría eludir la validación de solicitudes para lanzar ataques de cross-site scripting.
#### Probabilidad: Bajo
Un atacante necesita eludir la validación de solicitudes para lanzar un ataque de cross-site scripting. Las técnicas de evasión actualmente conocidas requieren que la víctima utilice una versión antigua de Internet Explorer.
#### Recomendación
Se recomienda codificar los campos utilizando el método HttpServerUtility.HtmlEncode() al mostrarlos en el navegador web y realizar validación de entrada para garantizar que los valores ingresados sean realistas para el campo. Para más información, consulte las directrices de seguridad de Microsoft ASP.NET disponibles en el siguiente enlace:

[https://docs.microsoft.com/en-us/aspnet/aspnet/overview/web-development-best-practices/what-not-to-do-in-aspnet-and-what-to-do-instead#security]()
