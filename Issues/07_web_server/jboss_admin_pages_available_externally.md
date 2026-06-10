---
category: "APP-CNF"
cvss: "5.3"
---
### Páginas de Administración de JBoss Accesibles Externamente
{Las páginas de la consola de administración Web y JMX de JBoss||La página de la consola de administración Web y JMX de JBoss} {fueron encontradas||fue encontrada} accesibles externamente en {las siguientes URLs||la siguiente URL}. Nótese que se requiere autenticación para acceder a {estas páginas||esta página}.

{==OPTION URL/web-console/==}
{==OPTION URL/jmx-console/==}

{==OPTION==} Adicionalmente, {las siguientes páginas||la siguiente página} relacionadas con los Servicios Web de JBoss {fueron encontradas||fue encontrada} accesibles para usuarios anónimos, aunque la funcionalidad no parece estar configurada:

{==URL/jbossws/==}
#### Impacto: Alto
Un atacante que obtenga acceso a {las páginas de la consola de administración de JBoss||la página de la consola de administración de JBoss} podría potencialmente comprometer el servidor y obtener acceso a otros sistemas internos.
#### Probabilidad: Bajo
Estos recursos serían identificados rápidamente por un atacante; sin embargo, también necesitaría credenciales válidas para comprometer el sistema.
#### Recomendación
Considerar restringir el acceso a las direcciones IP de confianza. Se puede encontrar más información en el siguiente enlace:

[https://tomcat.apache.org/tomcat-7.0-doc/config/filter.html#Remote_Address_Filter]()

Asegurarse de que se utilicen contraseñas complejas para proteger las consolas de administración.
