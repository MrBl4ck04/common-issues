---
category: "APP-CNF"
cvss: "5.3"
report_on_external_network_test: true
---
### phpMyAdmin Habilitado Externamente
Se encontró una página de portal de inicio de sesión de la consola phpMyAdmin accesible desde internet en la siguiente URL:

`{==URL==/phpmyadmin/index.php?route=/}`

phpMyAdmin es una herramienta de administración de bases de datos MySQL que no debería estar expuesta públicamente.
#### Impacto: Medio
Un atacante que obtenga acceso a la consola administrativa de phpMyAdmin, ya sea mediante un ataque de fuerza bruta, ingeniería social o credenciales filtradas, podría comprometer potencialmente la base de datos y lanzar ataques adicionales contra el servidor web, incluyendo lectura y modificación de datos, ejecución de consultas arbitrarias y, en algunos casos, ejecución de código en el servidor.
#### Probabilidad: Medio
Un atacante podría descubrir la existencia de la página de inicio de sesión relativamente rápido, ya que es probable que sea detectada por varios escáneres automatizados. Para continuar con la explotación, el atacante necesitaría una cuenta válida de phpMyAdmin.
#### Recomendación
Si el acceso a esta consola no es necesario de forma externa, deshabilitar la interfaz. Alternativamente, aplicar controles de acceso basados en IP que restrinjan el acceso únicamente a direcciones de confianza. Revisar las políticas y procedimientos relacionados con los servicios permitidos externamente y asegurarse de que existan procedimientos de control de cambios para hacer cumplir dichas restricciones.

Más información sobre la seguridad de phpMyAdmin puede encontrarse en: [https://www.phpmyadmin.net/security]()
