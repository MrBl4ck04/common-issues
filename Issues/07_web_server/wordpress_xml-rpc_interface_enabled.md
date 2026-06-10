---
category: "APP-CNF"
cvss: "N/A"
report_on_external_network_test: true
---
### Interfaz XML-RPC de WordPress Habilitada
La interfaz XML-RPC de WordPress está habilitada en el sitio web afectado y está disponible en la siguiente URL:

http://SITE/xmlrpc.php
#### Impacto: Medio
La interfaz XML-RPC aumenta la superficie de ataque para un atacante cuando intenta explotar el sitio web. {==OPTION==} Adicionalmente, existen vulnerabilidades conocidas en la versión de WordPress actualmente instalada que pueden ser explotadas mediante la interfaz XML-RPC (véase la sección {==XREF==}).
#### Probabilidad: Bajo
Un atacante necesitaría explotar una vulnerabilidad en la interfaz XML-RPC. No existen vulnerabilidades conocidas en la interfaz XML-RPC de la versión instalada de WordPress ({==3.6==}).
#### Recomendación
Si la interfaz XML-RPC no está en uso, se recomienda deshabilitarla. Esto puede hacerse a través de plugins de WordPress o utilizando el servicio web para restringir el acceso al archivo "xmlrpc.php".

{==OPTION Apache:==} Para Apache, la siguiente configuración denegará el acceso al archivo "xmlrpc.php":

```
<Files xmlrpc.php>
Deny from all
</Files>
```

{==OPTION Nginx:==} Para Nginx, la siguiente configuración denegará el acceso al archivo "xmlrpc.php":

```
location = /xmlrpc.php {
   deny all;
   access_log off;
   log_not_found off;
}
```
