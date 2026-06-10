---
category: "APP-XSS"
cvss: "6.1"
report_on_external_network_test: true
---
### Cross-Site Scripting Reflejado (XSS)
Las páginas web del sitio afectado son vulnerables a cross-site scripting reflejado. Esto permite que la sesión de un usuario sea secuestrada o que un atacante tome control del navegador del usuario.

Para que el cross-site scripting reflejado sea explotado por un atacante, la víctima debe visitar un enlace especialmente construido por el atacante, por ejemplo, enviado a la víctima por correo electrónico. La tabla a continuación lista las páginas con campos vulnerables encontrados. A continuación se presenta un ejemplo de prueba de concepto. Nótese que podrían existir otras páginas vulnerables que no están listadas.

Página
Campos
{==RELATIVEURL==}
{==LISTOFFIELDS==}

{==Describe a realistic attacking scenario - alert box should only be used where limitations are in place.
Can you actually target other users? For self XSS, how can you deliver a practical attack against other users?==}

Más información sobre los riesgos relacionados con cross-site scripting puede encontrarse en la siguiente URL:

[https://www.dionach.com/blog/the-real-impact-of-cross-site-scripting]()
#### Impacto: Alto
{==(Option: Please verify that session cookie is not HTTPOnly and that you can hijack session. Otherwise say that you can take control of victim's browser)==} {==IFLOGIN==} Un atacante puede aprovechar esta vulnerabilidad para robar cookies de sesión y secuestrar las cuentas de los usuarios, realizando acciones arbitrarias en su nombre, o {==acceder a sus datos personales==}. Esto también puede derivar en ataques adicionales como la creación de portales de inicio de sesión falsos para recolectar credenciales de usuarios, o ataques de descarga silenciosa para obtener acceso a los sistemas de los usuarios. {==ETC==}. Existe un impacto en la reputación de la organización si esta vulnerabilidad se hace pública o si un cliente tiene información personal expuesta como resultado. Los atacantes y phishers también pueden intentar atacar al personal de la organización mediante esta vulnerabilidad para obtener información personal o acceso interno.
#### Probabilidad: Medio
El cross-site scripting es una vulnerabilidad bien conocida que se utiliza ampliamente en ataques de phishing. Requiere un elemento de ingeniería social.{==Mention if the victim needs to be authenticated. Also XREF to CSRF for delivering payloads in POST requests.==}
#### Recomendación
Se recomienda codificar todos los campos al mostrarlos en el navegador web. {==OPTIONdotnet==} La codificación puede realizarse utilizando el método "HttpServerUtility.HtmlEncode()" de ASP.NET. {==OPTIONphp==} La codificación puede realizarse utilizando la función "htmlentities()" de PHP. {==OPTIONjsp==} La codificación puede realizarse utilizando la etiqueta JSTL "<c:out>". {==OPTIONClassicASP==} La codificación puede realizarse utilizando el método "Server.HTMLEncode()". Esto debe aplicarse a toda la información que provenga del navegador del usuario y se muestre en una página web. Véase el siguiente enlace de OWASP para más información:

[https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html]()

Nótese que existen muchas formas de explotar el cross-site scripting, como se muestra en la hoja de referencia de evasión de filtros XSS en la siguiente URL:

[https://cheatsheetseries.owasp.org/cheatsheets/XSS_Filter_Evasion_Cheat_Sheet.html]()

{==OPTIONBlindXSS==}Nótese que los payloads de cross-site scripting pueden reflejarse en otros componentes, aplicaciones o secciones del sitio web que no formaban parte del alcance de este trabajo, como paneles administrativos internos.
