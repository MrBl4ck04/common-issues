---
category: "PWD"
cvss: "7.2"
---
### Windows Almacena Contraseñas en Texto Claro en Memoria
Fue posible obtener credenciales de Windows en texto claro desde la memoria en el sistema{s||} afectado{s||} listado{s||} anteriormente. Utilizando una herramienta pública llamada Mimikatz, fue posible obtener la contraseña en texto claro de la cuenta {=="DOMAIN\USERNAME"==}, {==OPTION==} que tenía derechos de administrador en el dominio.

El proceso de obtención de estas contraseñas en texto claro se muestra a continuación. Tenga en cuenta que se requieren derechos de Administrador local en el sistema para realizar este ataque. Nótese también que la contraseña a continuación ha sido enmascarada.

```
PS > .\mimikatz.exe
mimikatz # privilege::debug
Privilege '20' OK
mimikatz # sekurlsa::logonpasswords
<...>
* Username : USERNANE
* Domain   : DOMAIN
* Password : MASKED_PASSWORD
```
#### Impacto: Alto
Un atacante puede obtener contraseñas en texto claro desde la memoria. Dado que estas credenciales correspondían a una cuenta con privilegios de Administrador de dominio, esto resultó en el compromiso completo del dominio de Active Directory {==DOMAIN==}. Esto podría resultar en el control total del entorno organizacional.
#### Probabilidad: Bajo
Las técnicas para obtener contraseñas en texto claro desde la memoria son ampliamente conocidas y existen varias herramientas públicamente disponibles para realizar estos ataques. Sin embargo, un atacante primero necesitaría obtener privilegios de administrador local en el {==servidor==}.
#### Recomendación
Se recomienda implementar diversas defensas para prevenir y detectar este tipo de ataques. El siguiente documento de SANS contiene más información:

[https://www.sans.org/reading-room/whitepapers/detection/mimikatz-overview-defenses-detection-36780]()
