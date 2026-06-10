---
category: "APP-CNF"
cvss: "9.3"
report_on_external_network_test: true
---
### Cross-Site Request Forgery (CSRF)
{Los sitios web afectados listados anteriormente||El sitio web en la URL} {son||es} vulnerable{||s} a cross-site request forgery (CSRF) en todas las páginas que realizan acciones como actualizaciones y eliminaciones. Un ataque CSRF fuerza al navegador de una víctima autenticada a enviar una solicitud a una aplicación web vulnerable, que luego realiza la acción elegida en nombre de la víctima. Un ejemplo es el siguiente código HTML, que {==cambia la dirección de correo electrónico del usuario==}:

```
{==<html><form><input...>==}
```

Cuando un usuario autenticado en el sitio web visita una página que contiene el código HTML anterior, el navegador web envía una solicitud "{==ChangeEmail==}" al servidor web en el contexto del usuario autenticado, provocando que el sitio web {==actualice la dirección de correo electrónico del usuario==}. Tenga en cuenta que, dado que el usuario está autenticado, los navegadores web adjuntan automáticamente la cookie de sesión del usuario a la solicitud.

Consulte la siguiente referencia de OWASP para obtener más información:

[https://owasp.org/www-community/attacks/csrf]()
#### Impacto: Alto
Un atacante que explote este problema podría {==modificar la información de la cuenta de la víctima, lo que llevaría a la toma de control de la cuenta y al acceso adicional a datos y funcionalidades sensibles==}.
#### Probabilidad: Medio
La víctima necesita estar autenticada y el atacante necesita tener conocimiento del sitio web. {==OPTION==} Algunas de las acciones se realizan con solicitudes GET, lo que significa que una víctima solo necesita hacer clic en un enlace malicioso al sitio web. El atacante necesita lograr que la víctima visite un sitio web bajo el control del atacante o que sea vulnerable a cross-site scripting.
#### Recomendación
{==OPTION==} Se recomienda utilizar la protección CSRF del framework para restringir las acciones a métodos POST y agregar un campo de clave oculta a los formularios que valide las solicitudes. La clave oculta debe ser única para la solicitud de página y validada al realizar el envío. Consulte el siguiente enlace de OWASP para obtener más información.

[https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html]()

Adicionalmente, considerar establecer el atributo "SameSite" en la cookie de sesión del sitio web, como se discute en la sección {==XREFInsufficientCookieProtection==}.
