---
category: "APP-VUL"
cvss: "7.5"
report_on_external_network_test: true
---
### WordPress XML-RPC API: Ataque de Amplificación de Fuerza Bruta
La interfaz de programación de aplicaciones (API) XML-RPC de WordPress está habilitada en {los sitios web afectados||el sitio web afectado} y está disponible en {las siguientes URLs||la siguiente URL}, {que son||que es} vulnerable{||s} a ataques de amplificación de fuerza bruta contra credenciales de usuario:

http://SITE/xmlrpc.php

Cuando se envía una solicitud especialmente diseñada con múltiples combinaciones del mismo nombre de usuario y contraseñas diferentes, esta interfaz mostrará si las credenciales son válidas. {==OPTION==}Cabe señalar que, dado que es posible obtener una lista de nombres de usuario de WordPress válidos debido a un ataque de enumeración de usuarios (véase la sección {==XREF==}), un atacante puede usar esta interfaz para lanzar un ataque de fuerza bruta contra las contraseñas de los usuarios.

El siguiente ejemplo de prueba de concepto muestra cómo un atacante puede utilizar el método system.multicall predeterminado para realizar fuerza bruta en los inicios de sesión de WordPress. En el siguiente ejemplo, se enviaron dos combinaciones incorrectas de nombre de usuario y contraseña. Sin embargo, esto se probó con hasta 10 credenciales simultáneas.

POST {==URL==}
```
<?xml version="1.0" encoding="iso-8859-1"?>
<methodCall><methodName>system.multicall</methodName>
<params>
<param>
<value>
<array><data>
    <value><struct>     <member><name>methodName</name><value><string>wp.getCategories</string></value></member>
        <member><name>params</name><value><array><data>
            <value><string>dionach</string></value>
            <value><string>invalid-password</string></value>
        </data></array></value></member>
    </struct></value>
    <value><struct>        <member><name>methodName</name><value><string>wp.getCategories</string></value></member>
        <member><name>params</name><value><array><data>
            <value><string>dionach</string></value>
            <value><string>{==masked valid password==}</string></value>
        </data></array></value></member>
    </struct></value>
</data></array></value></param>
</params></methodCall>
```
La respuesta del servidor indica que las credenciales proporcionadas en el primer método eran inválidas, mientras que las credenciales en el segundo método eran válidas.

{==Server response showing success and failure==}
Los atacantes pueden aprovechar el método system.multicall para intentar adivinar un gran número de contraseñas con una sola solicitud HTTP contra la aplicación WordPress, eludiendo las herramientas de seguridad diseñadas para detectar y bloquear intentos de fuerza bruta.

Tenga en cuenta que otros métodos predeterminados de WordPress pueden utilizarse para iniciar este ataque.
#### Impacto: Medio
Un atacante que logre obtener credenciales válidas podría obtener acceso a las cuentas de usuario y a la información personal asociada a ellas. Además, si las credenciales pertenecen a un usuario administrativo, el atacante podría tomar el control administrativo del sitio web.
#### Probabilidad: Medio
Un atacante requerirá conocimiento de nombres de usuario{==OPTION:, lo cual es posible debido al problema de enumeración de usuarios (véase la sección XREF)==}. Los usuarios también necesitarían usar contraseñas bastante débiles, como palabras de diccionario o nombres comunes.
#### Recomendación
Si la interfaz XML-RPC no está en uso, se recomienda deshabilitarla. Esto puede hacerse a través de plugins de WordPress o utilizando el servidor web para restringir el acceso al archivo "xmlrpc.php".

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

Alternativamente, plugins como WordFence permiten configurar cuántos intentos se permiten antes de bloquear dichas solicitudes.

Finalmente, el uso del método system.multicall puede bloquearse, por ejemplo mediante el uso de un firewall de aplicaciones web que tenga esta funcionalidad. Sin embargo, tenga en cuenta que esto puede no evitar que un atacante utilice solicitudes de método único para eludir otras protecciones de fuerza bruta, como los mecanismos CAPTCHA.
