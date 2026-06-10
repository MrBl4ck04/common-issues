---
category: "CNF"
cvss: "8.7"
---
### Preferencias de Directiva de Grupo Exponen Contraseñas de Administrador
La Directiva de Grupo se utiliza para establecer la contraseña de las cuentas locales en varios sistemas de la red. Las contraseñas de estas cuentas se almacenan usando una clave de cifrado estática en archivos legibles en los controladores de dominio. La clave de cifrado está disponible públicamente y, por tanto, obtener las contraseñas en texto claro es trivial.

{==UNCPATH==}
```
Username:
Password:
```
#### Impacto: Alto
Un atacante que obtenga acceso a estas contraseñas podría comprometer rápidamente un gran número de sistemas internos y potencialmente comprometer todo el dominio. Esto podría resultar en la pérdida total del control sobre el entorno de Active Directory.
#### Probabilidad: Alto
Esta vulnerabilidad es ampliamente conocida y existen varias herramientas disponibles públicamente que pueden buscar y descifrar automáticamente las contraseñas.
#### Recomendación
Se recomienda evitar establecer contraseñas de administrador local mediante las preferencias de Directiva de Grupo. Alternativamente, considere implementar la Solución de Contraseña de Administrador Local de Windows (Windows LAPS), que cambia automáticamente la contraseña del Administrador a una contraseña única y robusta en cada sistema, cambia la contraseña cada dos semanas y almacena las contraseñas en Active Directory. Consulte el siguiente artículo para más información:

[https://learn.microsoft.com/en-us/windows-server/identity/laps/laps-overview]()
