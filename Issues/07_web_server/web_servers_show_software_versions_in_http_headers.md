---
category: "APP-CNF"
cvss: "5.3"
---
### Los Servidores Web Revelan Versiones de Software en las Cabeceras HTTP
{Los servidores web||El servidor web} listados anteriormente {muestran||muestra} las versiones de varios software instalados en {sus||sus} cabeceras HTTP.

{==HOSTS==}
#### Impacto: Bajo
La información de versiones puede ser útil para un atacante al buscar vulnerabilidades. Se expone información innecesaria del sistema.
#### Probabilidad: Medio
Un simple escaneo o captura de banner obtendría esta información de las cabeceras HTTP.
#### Recomendación
{==OPTION IF >= IIS 10.0==} En IIS 10 build 1709 y superior, es posible eliminar la cabecera del servidor agregando las siguientes líneas al archivo de configuración:

```
<system.webServer>
  <security>
    <requestFiltering removeServerHeader="true" />
  </security>
<system.webServer/>
```

{==OPTION IF <= IIS 10.0 and >= IIS 7.0==} Existen varios mecanismos para eliminar cabeceras HTTP innecesarias en IIS. Considerar el uso de un módulo de código nativo, que permite eliminar cabeceras de manera fácil de implementar y escalable. El siguiente artículo proporciona más información:

[https://www.dionach.com/easily-remove-unwanted-http-headers-in-iis-7-0-to-8-5/]()

{==OPTION IF <= IIS 6.0==} Establecer el parámetro de tiempo de ejecución "enableVersionHeader" en false dentro del elemento "httpRuntime" en el esquema de configuración de ASP.NET. Ver el siguiente enlace para más información:

[https://msdn.microsoft.com/en-gb/library/system.web.configuration.httpruntimesection.enableversionheader.aspx]()

Usar URLScan para evitar que IIS 6.0 muestre su número de versión en las cabeceras HTTP devueltas. URLScan es una herramienta gratuita desarrollada por Microsoft, diseñada para reforzar IIS y mejorar su seguridad. Más información sobre URLScan y sus características se puede encontrar en el siguiente enlace:

[https://docs.microsoft.com/en-gb/iis/extensions/working-with-urlscan/urlscan-overview]()

{==OPTION ASPNET header on IIS==} Es posible eliminar la cabecera X-AspNet-Version agregando las siguientes líneas al archivo de configuración:

```
<system. Web>
<httpRuntime enableVersionHeader="false" />
<system. Web/>
```
{==OPTION X-Powered-By header on IIS==} Nótese que se pueden usar otros métodos para eliminar estas cabeceras, incluida la cabecera X-Powered-By. Más información se puede encontrar en el siguiente artículo de Microsoft:

[https://techcommunity.microsoft.com/blog/iis-support-blog/remove-unwanted-http-response-headers/369710]()

{==OPTION Nginx==} En la configuración de Nginx, establecer lo siguiente:

```
server_tokens off
```

{==OPTION APACHE==} Modificar el siguiente parámetro de directiva en el archivo de configuración "httpd.conf" de Apache garantizará que solo se devuelva la cabecera básica "Apache".

```
ServerTokens Prod
ServerSignature Off
```

"ServerSignature Off" le indica a Apache que no muestre la versión del servidor en páginas de error u otras páginas que genera. "ServerTokens Prod" le indica a Apache que solo devuelva "Apache" en la cabecera Server.

{==OPTION==} Para desactivar la cabecera "X-Powered-By" de PHP, establecer la variable "expose_php" en "off" en el archivo php.ini.

{==OPTION JETTY==} Para las versiones más recientes de Jetty, establecer la siguiente opción en el archivo de configuración deshabilitará la cabecera de versión del servidor.

```
jetty.httpConfig.sendServerVersion=false
```

{==OPTION LIGHTTPD==} Para lighttpd, establecer la siguiente opción en el archivo de configuración "server-tag.conf" deshabilitará la cabecera de versión del servidor.

```
server.tag = ""
```
