---
category: "UPD"
cvss: "TBC"
---
### Versiones Desactualizadas de vCenter
El sistema afectado{s||} {ejecutaban||ejecutaba} {||una} versión{es||} desactualizada{s||} de VMware vCenter. La última versión de vCenter es {==VERSION==} (build {==BUILD==}). {==Consultar [https://kb.vmware.com/s/article/1014508]() y actualizar según corresponda ==}

{==HOSTS==}
#### Impacto: Alto
Se han reportado varias vulnerabilidades de seguridad en la{||s} versión{es||} de vCenter indicada{||s} anteriormente, las cuales podrían conducir a {==escalada de privilegios, evasión de autenticación y ejecución de código, o podrían utilizarse para provocar una denegación de servicio==}. Además, las versiones antiguas de vCenter incluyen instalaciones de versiones desactualizadas de software de terceros, como Java y Apache Tomcat.
#### Probabilidad: Medio
La mayoría de las vulnerabilidades reportadas en las versiones anteriores han sido divulgadas de forma privada, por lo que no existe código de exploit disponible públicamente. Dado que el servidor{||es} indicado{||s} es crítico para las operaciones, {es||son} más probable{||} de ser objetivo de un ataque interno que otros sistemas menos críticos.
#### Recomendación
Se recomienda probar y actualizar a la última versión de vCenter. Asimismo, se recomienda revisar los procesos de gestión de parches para asegurarse de que todos los hosts sean parcheados y actualizados de manera oportuna.
