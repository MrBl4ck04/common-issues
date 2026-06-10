---
category: "APP-DAT"
cvss: "5.4"
---
### Las Páginas del Sitio Web Cargan Contenido Mixto
Las páginas del sitio web afectado{s||} intentan cargar contenido a través de HTTP desde las fuentes listadas a continuación, aunque el sitio web {websites are||website is} se accede a través de HTTPS.

{==Sources==}
#### Impacto: Medio
Un atacante que realice un ataque de intermediario (Man in the Middle / MitM) podría interceptar o manipular el contenido solicitado a través de HTTP. Adicionalmente, los usuarios con navegadores modernos verán una advertencia de seguridad como resultado de que una página cargada sobre HTTPS intente cargar contenido a través de HTTP, y algunos navegadores modernos rechazarán cargar los recursos inseguros.
#### Probabilidad: Bajo
Un atacante deberá estar en la misma red local que un usuario que accede al sitio web{s||} para interceptar información sensible, y el ataque requiere un nivel de conocimiento especializado. Muchos navegadores están bloqueando el contenido HTTP en sitios HTTPS, por lo que los problemas de usabilidad serán más frecuentes para los usuarios. Sin embargo, los usuarios pueden optar por ignorar el comportamiento normal del navegador y permitir que se cargue contenido inseguro.
#### Recomendación
Se recomienda garantizar que todo el contenido incluido en las páginas HTTPS provenga de fuentes HTTPS. Tenga en cuenta que omitir el protocolo y anteponer una doble barra diagonal a un enlace, como se hace en el ejemplo a continuación, utilizará el protocolo en uso en ese momento por la página.

{==//example.com==}
