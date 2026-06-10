---
category: "APP-CNF"
cvss: "5.3"
report_on_external_network_test: true
---
### Versión de WordPress Divulgada
{==OPTION==} El sitio web muestra la versión exacta de WordPress en uso (versión {==VERSIONNUM==}) en el archivo readme:

http://SITE/readme.html
{==SCREENSHOT==}

{==OPTION==} La versión también se divulga en el código fuente XML de los feeds RSS:

http://SITE/feed/
```
<generator>http://wordpress.org/?v={==VERSIONNUM==}</generator>
```
#### Impacto: Bajo
La información de versión puede ser útil para un atacante cuando busca vulnerabilidades. Se expone información innecesaria del sistema.
#### Probabilidad: Medio
{==OPTION==} El archivo readme es sencillo de encontrar y es parte de la instalación predeterminada de WordPress. {==OPTION==} La etiqueta "generator" puede encontrarse examinando el código fuente XML del feed RSS.
#### Recomendación
{==OPTION==} Eliminar el archivo "readme.html" del sitio web.

{==OPTION==} Considerar el uso de un plugin que elimine los metadatos de versión del sitio. Un ejemplo de plugin se describe en la siguiente URL:

[https://wordpress.org/plugins/meta-generator-and-version-info-remover]()
