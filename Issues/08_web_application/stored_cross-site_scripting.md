---
category: "APP-XSS"
cvss: "6.1"
report_on_external_network_test: true
---
### Cross-Site Scripting Almacenado (XSS)
Las páginas a continuación son vulnerables a cross-site scripting almacenado. El cross-site scripting almacenado permite a un atacante con acceso a estas páginas ingresar JavaScript que posteriormente será ejecutado en el contexto del navegador de otro usuario. Se trata de un ataque indirecto que permite secuestrar la sesión del usuario o que un atacante tome control del navegador de la víctima. Nótese que podrían existir otras páginas vulnerables que no están listadas a continuación.

Página
Campos
{==RELATIVEURL==}
{==LISTOFFIELDS==}

{==EXAMPLE WITH SCREENSHOT (document.cookie)==}

Más información sobre los riesgos relacionados con cross-site scripting puede encontrarse en la siguiente URL:

[https://www.dionach.com/blog/the-real-impact-of-cross-site-scripting]()
#### Impacto: Alto
{==(Option: Please verify that session cookie is not HTTPOnly and that you can hijack session. Otherwise say that you can take control of victim's browser)==} {==IFLOGIN==} Un atacante puede aprovechar esta vulnerabilidad para robar cookies de sesión y secuestrar las cuentas de los usuarios, realizando acciones arbitrarias en su nombre, o {==acceder a sus datos personales==}. Esto también puede derivar en ataques adicionales como la creación de portales de inicio de sesión falsos para recolectar credenciales de usuarios, o ataques de descarga silenciosa para obtener acceso a los sistemas de los usuarios. {==ETC==}. Existe un impacto en la reputación de la organización si esta vulnerabilidad se hace pública o si un cliente tiene información personal expuesta como resultado. Los atacantes y phishers también pueden intentar atacar al personal de la organización mediante esta vulnerabilidad para obtener información personal o acceso interno.
#### Probabilidad: Alto
El cross-site scripting es una vulnerabilidad bien conocida y ampliamente explotada; sin embargo, se trata de un ataque indirecto. {==OPTION==} Solo los usuarios con rol {==ROLE==} podrán explotar esta vulnerabilidad.
#### Recomendación
Se recomienda codificar todos los campos al mostrarlos en el navegador web. {==EITHER==} La codificación puede realizarse utilizando el método "HttpServerUtility.HtmlEncode()" de ASP.NET. {==OR==} La codificación puede realizarse utilizando la función "htmlentities()" de PHP. {==OR (for JSP)==} La codificación puede realizarse utilizando la etiqueta JSTL "<c:out>". Esto debe aplicarse a toda la información que se muestre en una página web. Véase el siguiente enlace de OWASP para más información:

[https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html]()

Nótese que existen muchas formas de explotar el cross-site scripting, como se muestra en la hoja de referencia de evasión de filtros XSS en la siguiente URL:

[https://cheatsheetseries.owasp.org/cheatsheets/XSS_Filter_Evasion_Cheat_Sheet.html]()

{==OPTIONBlindXSS==}Nótese que los payloads de cross-site scripting pueden reflejarse en otros componentes, aplicaciones o secciones del sitio web que no formaban parte del alcance de este trabajo, como paneles administrativos internos.
