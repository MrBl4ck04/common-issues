---
category: "APP-CNF"
cvss: "5.3"
---
### Filtración de Información mediante el Servlet de Estado de JBoss
{Los servidores JBoss||El servidor JBoss} listados anteriormente {muestran||muestra} el servlet de estado en {las siguientes URLs||la siguiente URL}:

{==URL/status?full=true==}
{==SCREENSHOT==}
#### Impacto: Bajo
Se revela información del sistema de forma innecesaria.
#### Probabilidad: Medio
El servlet de estado está habilitado por defecto y será detectado por los escáneres de vulnerabilidades automatizados.
#### Recomendación
Si el servlet de estado no es necesario, debe deshabilitarse. Si es necesario, restringir el acceso únicamente a las direcciones IP de gestión de confianza. El servlet de estado puede deshabilitarse comentando la siguiente sección del archivo de configuración de JBoss:

{JBoss root}/deploy/jbossweb.deployer/ROOT.war/WEB-INF/web.xml
```
<servlet>
  <servlet-name>Status Servlet</servlet-name>
  <servlet-class>org.jboss.web.tomcat.service.StatusServlet</servlet-class>
</servlet>
<servlet-mapping>
  <servlet-name>Status Servlet</servlet-name>
  <url-pattern>/status</url-pattern>
</servlet-mapping>
```
