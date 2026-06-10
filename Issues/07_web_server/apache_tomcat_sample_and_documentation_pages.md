---
category: "APP-CNF"
cvss: "5.3"
---
### Páginas de Muestra y Documentación de Apache Tomcat
{Los sistemas afectados||El sistema afectado} {contienen||contiene} los archivos de documentación y muestra predeterminados de Tomcat.

{Los siguientes servidores Tomcat||El siguiente servidor Tomcat} {contienen||contiene} únicamente la documentación predeterminada de Tomcat:

{==URLs==}
#### Impacto: Bajo
Las páginas predeterminadas indican que {los servidores no han||el servidor no ha} sido suficientemente reforzado, y los archivos de muestra de Tomcat han sido históricamente una fuente común de vulnerabilidades. Las páginas de documentación de Tomcat también revelan la versión de Tomcat en uso. {==OPTION==} Nótese que esta versión de Tomcat parece estar desactualizada, como se discute en la sección {==XREFOldTomcat==}.
#### Probabilidad: Medio
Las páginas predeterminadas están disponibles en ubicaciones estándar y los escáneres de vulnerabilidades automatizados detectarán este problema. No se descubrieron vulnerabilidades en las páginas predeterminadas{==, a excepción de las identificadas en otras partes de este informe (ver sección XREFTomcatSampleFileXSS)==}.
#### Recomendación
Eliminar las páginas predeterminadas del {servidor||los servidores}. La siguiente guía de OWASP proporciona información adicional sobre el reforzamiento de Tomcat:

[https://www.owasp.org/index.php/Securing_tomcat]()
