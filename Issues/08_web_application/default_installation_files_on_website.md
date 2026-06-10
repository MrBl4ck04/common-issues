---
category: "APP-CNF"
cvss: "5.3"
report_on_external_network_test: true
---
### Archivos de Instalación Predeterminados en el Sitio Web
Los archivos de soporte de instalación de software están presentes en {los sitios web afectados||el sitio web afectado} listados anteriormente.

Entre los ejemplos se incluyen los siguientes archivos:

 * {==URL/site/INSTALL.mysql.txt==}
 * {==URL/site/INSTALL.pgsql.txt==}
 * {==URL/site/INSTALL.sqlite.txt==}
 * {==URL/site/INSTALL.txt==}
 * {==URL/site/LICENSE.txt==}
 * {==URL/site/UPGRADE.txt ==}
 * {==URL/site/COPYRIGHT.txt==}
 * {==URL/site/sites/README.txt==}
 * {==URL/site/scripts/test.script==}

{==OPTION==} Las notas de versión en {los sitios web||el sitio web} indican que la versión de {==Drupal==} en uso es "{==7.26==}", como se muestra a continuación:

{==URL/site/CHANGELOG.txt==}
#### Impacto: Bajo
Estos archivos indican que {los sitios web||el sitio web} no {han||ha} sido adecuadamente protegido{||s}, y revelan información que podría ser de utilidad para ataques posteriores.
#### Probabilidad: Medio
Estos archivos serán rápidamente identificados mediante escaneo automatizado o inspección manual.
#### Recomendación
Se recomienda eliminar estos archivos y revisar los procesos de gestión de cambios para asegurarse de que el contenido inapropiado y predeterminado no se coloque ni se mantenga en los sistemas de producción.
