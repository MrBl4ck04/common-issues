---
category: "APP-CNF"
cvss: "TBC"
---
### Cabeceras de Seguridad HTTP Faltantes
{Los sitios web afectados||El sitio web afectado} {carecen||carece} de varias cabeceras de seguridad HTTP útiles que podrían contribuir significativamente a mejorar la seguridad {de los sitios web||del sitio web}. Estas cabeceras son las siguientes:

 * {==Content-Security-Policy==}
 * {==X-Content-Type-Options==}
 * {==Strict-Transport-Security==}

{==OPTION==} Nótese que, si bien se observó que algunas páginas contaban con estas cabeceras, no se aplicaron de forma consistente en todo {los sitios web||el sitio web}.

{==OPTIONAPI==} Nótese que algunas de estas cabeceras están destinadas a utilizarse con respuestas HTML, por lo que podrían no proporcionar beneficios de seguridad adicionales a una API que no devuelve HTML.

Sin embargo, si la función de las cabeceras o los tipos de información que devuelve la API cambiaran (o pudieran cambiar en el futuro), se recomienda incluirlas como parte de un enfoque de defensa en profundidad. Consultar la siguiente URL para más información:

[https://cheatsheetseries.owasp.org/cheatsheets/REST_Security_Cheat_Sheet.html#security-headers]()

Para más información sobre las cabeceras de seguridad HTTP y una descripción detallada, consultar el siguiente artículo:

[https://cheatsheetseries.owasp.org/cheatsheets/HTTP_Headers_Cheat_Sheet.html]()
#### Impacto: Medio
Al no utilizar mecanismos de seguridad estandarizados y bien probados, como las cabeceras de seguridad HTTP en este caso, {los sitios web||el sitio web} permanece más susceptible a ciertos tipos de ataques que podrían evitarse o mitigarse fácilmente.
#### Probabilidad: Bajo
Un atacante necesitaría explotar una vulnerabilidad de seguridad existente en {los sitios web||el sitio web} para aprovecharse de la falta de cabeceras de seguridad HTTP.
#### Recomendación
Considerar implementar las cabeceras de seguridad HTTP disponibles como medio para mejorar la seguridad general {de los sitios web||del sitio web}. Consultar el artículo mencionado anteriormente para más información.

{==OPTION Apache Tomcat==} Para Apache Tomcat, modificar y descomentar las opciones relevantes en la sección "Built In Filter Definitions" del archivo web.xml. Consultar el siguiente artículo para más información:

[https://tomcat.apache.org/tomcat-9.0-doc/config/filter.html#HTTP_Header_Security_Filter]()

{==OPTIONWordPress==} El siguiente plugin de WordPress puede utilizarse para configurar cabeceras de seguridad si no se tiene acceso a la configuración del servidor web:

[https://wordpress.org/plugins/headers-security-advanced-hsts-wp]()

{==Drupal==} Módulos de Drupal desarrollados públicamente, como los que se muestran a continuación, pueden utilizarse para configurar cabeceras de seguridad si no se tiene acceso a la configuración del servidor web:

{==CSP==} [https://www.drupal.org/project/csp]()

{==HSTS==} [https://www.drupal.org/project/hsts]()

Dado que los módulos son desarrollados por la comunidad en general, pueden contener errores de software no intencionados. Por lo tanto, asegurarse de realizar pruebas suficientes antes de implementarlos.
