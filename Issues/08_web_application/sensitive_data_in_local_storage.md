---
category: "APP-DAT"
cvss: "4.3"
---
### Datos Sensibles en Almacenamiento Local
El sitio web afectado almacena {==el token de autorización de la API en el almacenamiento local==}, haciéndolo accesible mediante JavaScript, como se muestra a continuación.

```
>>> localStorage
{==VALUES==}
```

Esto significa que un atacante que pueda explotar vulnerabilidades de cross-site scripting (véase la sección {==XREF XSS==}) u obtener acceso al almacenamiento local del navegador de alguna otra forma, podrá leer esta información.
#### Impacto: Medio
Un atacante que explote exitosamente problemas de cross-site scripting podría {==secuestrar el token de API de un administrador, permitiéndole realizar acciones como administrador en el sitio web==}.
#### Probabilidad: Bajo
Un atacante necesita explotar exitosamente una vulnerabilidad de cross-site scripting en el sitio web, u obtener acceso al almacenamiento local del navegador de alguna otra forma.
#### Recomendación
Se recomienda considerar almacenar {==el token==} como una cookie con el atributo "HttpOnly" configurado, de modo que no pueda ser accedida mediante JavaScript. Adicionalmente, se debe establecer el atributo "secure" en esta cookie para que no sea enviada a través de conexiones HTTP en texto claro, y el atributo "SameSite" debe configurarse como "Strict" para prevenir la fuga de información entre orígenes.

{==OPTION ASP.NET==} Más información sobre estos atributos y cómo configurarlos en ASP.NET está disponible en las siguientes URLs:

[https://msdn.microsoft.com/en-gb/library/system.web.httpcookie.httponly]()
[https://msdn.microsoft.com/en-gb/library/system.web.httpcookie.secure]()
[https://docs.microsoft.com/en-us/dotnet/api/system.web.httpcookie.samesite]()
[https://learn.microsoft.com/en-us/previous-versions/dotnet/netframework-4.0/ms228262(v=vs.100)]()

{==OPTION PHP==} Más información sobre estos atributos y cómo configurarlos en PHP está disponible en las siguientes URLs:

[https://secure.php.net/manual/en/session.configuration.php#ini.session.cookie-httponly]()
[https://secure.php.net/manual/en/session.configuration.php#ini.session.cookie-secure]()
[https://www.php.net/manual/en/session.configuration.php#ini.session.cookie-samesite]()
[https://secure.php.net/manual/en/function.setcookie.php]()

Si esto no es posible, considerar almacenar la información sensible en el almacenamiento de sesión en lugar del almacenamiento local, de modo que no esté disponible una vez finalizada la sesión de la página. Más información sobre el almacenamiento de sesión puede encontrarse en la URL a continuación:

[https://developer.mozilla.org/en-US/docs/Web/API/Window/sessionStorage]()

Nótese que si el token de API se almacena en una cookie, esto podría exponer el sitio web a cross-site request forgery. Por tanto, la aplicación deberá restringir las acciones sensibles a métodos POST y añadir un campo de clave oculta en los formularios que valide las solicitudes. La clave oculta debe ser única para cada solicitud de página y validada al enviarse. Véase el siguiente enlace de OWASP para más información.

[https://owasp.org/www-community/attacks/csrf]()
