---
category: "APP-CNF"
cvss: "5.3"
---
### Sitio Web Permite Listado de Directorios
El{||Los} sitio{||s} web afectado{||s} {tiene||tienen} el listado de directorios habilitado en los siguientes directorios y sus subdirectorios. Esto puede exponer archivos sensibles que normalmente no son visibles y también puede ser útil para un atacante cuando intenta ataques de carga de archivos.

{==URLs==}
#### Impacto: Bajo
No se divulgó información sensible. Sin embargo, si otros directorios no descubiertos en esta prueba están disponibles externamente, podría exponerse información más sensible.
#### Probabilidad: Medio
La mayoría de los escáneres de vulnerabilidades automatizados encontrarán este problema.
#### Recomendación
{==OPTION APACHE==}
Deshabilitar el listado de directorios eliminando la opción Indexes de la directiva "Options" en los archivos de configuración de Apache.

{==OPTION IIS==}
Deshabilitar el listado de directorios en IIS modificando los permisos del sitio web como se describe en el siguiente artículo de Microsoft:

[https://docs.microsoft.com/en-us/iis/configuration/system.webserver/directorybrowse]()

{==OPTION JETTY==}
Para deshabilitar el listado de directorios por defecto en Jetty, establecer el siguiente valor de configuración:

```
webAppContext.setInitParameter("org.eclipse.jetty.servlet.Default.dirAllowed", "false");
```
