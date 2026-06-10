---
category: "APP-CNF"
cvss: "2.7"
---
### WebDAV Está Habilitado en el Servidor Web
{Los servidores web||El servidor web} listados anteriormente {están ejecutándose||está ejecutándose} con WebDAV habilitado. WebDAV es una extensión estándar de la industria para la especificación HTTP. Agrega la capacidad para que los usuarios autorizados añadan y gestionen remotamente el contenido de un servidor web.
#### Impacto: Medio
Si está mal configurado, esto puede llevar a filtración de información y acceso no autorizado {a los servidores web||al servidor web} y a la estructura de directorios. Su presencia también puede sugerir que {los servidores web no han||el servidor web no ha} sido suficientemente reforzado para eliminar componentes innecesarios.
#### Probabilidad: Bajo
Un atacante necesitaría autenticarse {en los servidores web||en el servidor web}.
#### Recomendación
Deshabilitar WebDAV si esta funcionalidad no se utiliza. Ver el siguiente artículo de Microsoft para información sobre cómo configurar WebDAV en IIS:

[https://docs.microsoft.com/en-gb/iis/configuration/system.webserver/webdav/]()
