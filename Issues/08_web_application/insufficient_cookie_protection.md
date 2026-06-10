---
category: "APP-ATH"
cvss: "3.1"
---
### Protección de Cookies Insuficiente
El sitio web{s set|| sets} {a number of cookies||the "NAME" session cookie} que {do||does} no hace uso de atributos de seguridad que notifican a los navegadores para proporcionar protecciones adicionales que restringirían el acceso a {the cookie||these cookies}.

La siguiente tabla muestra los atributos de seguridad faltantes para cada cookie:

| URL | Nombre de Cookie | HttpOnly | Secure | SameSite |
| | | | | |

{==OPTION==}Tenga en cuenta que el comportamiento de configurar "SameSite" en "Lax" es equivalente a no establecer el atributo y ofrece protección parcial.
#### Impacto: Medio
{==OPTIONHttpOnly==} La ausencia del atributo "HttpOnly" significa que la{==s==} cookie{==s==} puede{==n==} ser recuperada{==s==} mediante JavaScript, lo que permitiría a un atacante leer y modificar la cookie a través de una vulnerabilidad de Cross-Site Scripting (XSS) (véase la sección {==XREFXss==}). {==OPTIONSecure==} La ausencia del atributo "Secure" significa que la{==s==} cookie{==s==} se enviará{==n==} a través de conexiones HTTP sin cifrar, lo que podría permitir a un atacante interceptarla{==s==}. {==OPTIONSameSite==} La ausencia del atributo "SameSite" deja al sitio web{s||} más vulnerable a ataques de Cross-Site Request Forgery (CSRF) (véase la sección {==XREFCsrf==}).
#### Probabilidad: Bajo
Para explotar cualquiera de estos problemas, un atacante necesitaría realizar un ataque de intermediario (man-in-the-middle) o explotar otra vulnerabilidad en el sitio web{s||}.
#### Recomendación
Se recomienda implementar estos atributos de seguridad siempre que sea posible para proporcionar un mayor nivel de protección a la{==s==} cookie{==s==}. El siguiente artículo de Mozilla ofrece información adicional:

[https://developer.mozilla.org/en-US/docs/Web/HTTP/Cookies]()
