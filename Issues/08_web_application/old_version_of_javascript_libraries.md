---
category: "APP-VUL"
cvss: "4.7"
---
### Versiones Antiguas de Bibliotecas JavaScript
Se encontró que el sitio web afectado{s||} utiliza{||n} {==old versions of a number of JavaScript libraries/an old version of a JavaScript library==}. Los detalles se muestran a continuación.
{==Versions==}
{==Describe the vulns, provide CVEs if possible==}

{==OPTION==} Las versiones antiguas de bibliotecas JavaScript han sido asociadas con una serie de fallos de inyección de scripts que pueden dar lugar a ataques del lado del cliente. Para más detalles sobre las vulnerabilidades relacionadas con la{==s==} biblioteca{==s==} mencionada{==s==}, consulte la{==s==} siguiente{==s==} URL{s||}:
{==URLs==}

{==OPTION jQuery vulns, verify at https://research.insecurelabs.org/jquery/test/==}
[https://bugs.jquery.com/ticket/11290]()
[https://bugs.jquery.com/ticket/9521]()
[https://github.com/jquery/jquery/issues/2432]()
[https://nvd.nist.gov/vuln/detail/CVE-2011-4969]()
[https://bugs.jquery.com/ticket/11974]()

{==OPTION jQuery 1.x or 2.x==} Tenga en cuenta que las ramas de versión 1 y versión 2 de jQuery no tienen soporte y, por lo tanto, ya no recibirán actualizaciones de seguridad en el futuro.

{==OPTION Bootstrap==} Las versiones de Bootstrap anteriores a la versión 4 son vulnerables a una vulnerabilidad de cross-site scripting en circunstancias específicas. Consulte la siguiente URL para más detalles:

[https://github.com/twbs/bootstrap/issues/20184]()

Bootstrap versión 4 llegó al fin de su vida útil en enero de 2023 y ya no tiene soporte; consulte el calendario de versiones aquí:

[https://github.com/twbs/release]()
[https://blog.getbootstrap.com/2022/07/19/bootstrap-4-6-2/]()

{==OPTION oldmoment==} Todas las versiones de la biblioteca Moment anteriores a la versión 2.11.2 son vulnerables a una condición de denegación de servicio. Consulte la siguiente URL para más detalles:

[https://github.com/moment/moment/issues/2936]()
#### Impacto: Medio
{==These versions/This version==} de la{==s==} biblioteca{==s==} {==JavaScript==} {==are/is==} vulnerable{==s==} a cross-site scripting o inyección HTML. Adicionalmente, el uso de versiones antiguas de scripts podría introducir vulnerabilidades que están mitigadas en versiones más recientes del software.
#### Probabilidad: Bajo
Aunque existen exploits públicamente disponibles para {==estas versiones/esta versión==}, dependen de ciertas configuraciones para ser explotables. {==OPTION==} Durante las pruebas, estas configuraciones no parecieron estar en uso. {==OPTION==} Actualmente no se conocen exploits públicos para {==estas versiones/esta versión==}.
#### Recomendación
Se recomienda considerar la actualización del sitio web{s||} a la última versión estable de la{==s==} biblioteca{==s==} JavaScript mencionada{==s==}, y realizar revisiones periódicas para garantizar que se instale la versión segura más reciente. El monitoreo de las notas de versión y avisos de seguridad de las bibliotecas del lado del cliente puede realizarse mediante software y scripts automatizados.

{==OPTION multiple==} La{==s==} versión{==es==} más reciente{==s==} de {==AngularJS, jPlayer, jQuery y Bootstrap==} pueden descargarse desde los siguientes enlaces:

[https://angularjs.org/]()
[https://jplayer.org/download/]()
[https://getbootstrap.com/]()
[https://jquery.com/download/]()
[https://jqueryui.com/download/]()

{==OPTION==} Se recomienda verificar si existen copias adicionales de bibliotecas JavaScript en el sistema de archivos y consolidarlas en una única copia de la biblioteca donde sea posible.

{==OPTION==} Para las bibliotecas incluidas como parte de otros paquetes de software, consulte la documentación del proveedor para verificar si es posible actualizarlas de forma independiente y obtener orientación sobre cómo hacerlo.
