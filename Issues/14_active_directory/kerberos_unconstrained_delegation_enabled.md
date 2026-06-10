---
category: "CNF"
cvss: "7.6"
---
### Delegación Kerberos Sin Restricción Habilitada
La delegación sin restricción de Kerberos es una funcionalidad en Windows Active Directory que históricamente se utilizaba para permitir que los servidores solicitaran recursos de red en nombre de otros usuarios y equipos almacenando sus TGTs (Ticket Granting Tickets).
Dado que los TGTs se almacenan localmente, un atacante que logre obtener acceso administrativo local al equipo configurado para delegación sin restricción puede extraerlos de la memoria y suplantar a cualquier usuario o equipo que se haya conectado previamente al servidor comprometido, lo que puede llevar a movimiento lateral o escalada de privilegios en el dominio.

Se encontró que los siguientes {==equipos/usuarios==} están configurados con delegación sin restricción:
{==POC==}
$ findDelegation.py {==DOMAIN_FQDN==}/{==USER==}:{==PASSWORD==} -dc-ip {==DC_IP==}
PS> Get-ADComputer -f {TrustedForDelegation -eq $True} | Select Name
```
{==COMMAND_OUTPUT==}
```
#### Impacto: Alto
Este problema puede explotarse para realizar escalada de privilegios dentro de un entorno de Active Directory, lo que podría llevar al compromiso total del dominio.
#### Probabilidad: Bajo
Los problemas de seguridad en la delegación sin restricción de Kerberos son inherentes al diseño y, por lo tanto, son bien conocidos. Sin embargo, un atacante necesitará primero tomar control de la cuenta {==de equipo/usuario==} afectada para aprovecharse de este problema.
#### Recomendación
{==OPTION==} Se recomienda reemplazar la delegación sin restricción por delegación restringida y delegación restringida basada en recursos. Si bien esta última debe priorizarse por considerarse más segura, esta funcionalidad solo está disponible en Windows Server 2012 y versiones más recientes. Más información puede encontrarse en la siguiente URL:

[https://learn.microsoft.com/en-us/windows-server/security/kerberos/kerberos-constrained-delegation-overview]()

Además, el abuso de la delegación de Kerberos puede mitigarse parcialmente agregando cuentas de usuario sensibles, como el administrador de dominio, al grupo "Protected Users" y marcándolas como "La cuenta es confidencial y no se puede delegar" (véase la sección {==XREF_PRIVILEGED_USERS_NOT_PROTECTED==}). Esto evitará cualquier suplantación de dicha cuenta mediante delegación. Más información puede encontrarse en la siguiente URL.

[https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/how-to-configure-protected-accounts]()
