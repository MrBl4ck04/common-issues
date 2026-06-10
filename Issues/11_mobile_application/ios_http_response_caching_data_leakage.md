---
category: "MOB-COM"
cvss: "1.8"
---
### Filtración de Datos por Caché de Respuestas HTTP en iOS
Las aplicaciones iOS suelen utilizar objetos "UIWebView" para renderizar el contenido HTML de sitios web. El objeto "UIWebView" almacena automáticamente en caché las respuestas del servidor en el sistema de archivos local. Estos datos en caché pueden encontrarse en la base de datos "Cache.db", ubicada dentro de la carpeta "Library/Caches/" de la aplicación, como se muestra a continuación.

{==(This can be seen in the following proof of concept example...)==}

{==XREF Cache.db PATH==}
{==XREF SCREENSHOTS==}
#### Impacto: Alto
Un atacante que obtenga acceso a estas u otras bases de datos sin cifrar podría recuperar información sensible {==such as...==}. La integridad y confidencialidad de los datos almacenados en la aplicación podrían verse comprometidas. {==Talk specifically about this case if possible==}
#### Probabilidad: Bajo
Un atacante necesitaría primero obtener acceso root {==OPTION (see section XREF)==} a un dispositivo perdido o robado para poder explotar esta vulnerabilidad.
#### Recomendación
Para el almacenamiento en caché de respuestas HTTP, existen diversas estrategias que permiten a los desarrolladores limpiar el caché de la aplicación o evitar que almacene datos en caché, aunque la implementación variará según el diseño de la aplicación.

El objeto de clase URLCache puede utilizarse para eliminar todas las respuestas en caché, como se muestra a continuación:

```
URLCache.shared.removeAllCachedResponses()
```

Para más información sobre este objeto, consulte la documentación oficial:

[https://developer.apple.com/documentation/foundation/urlcache]()
