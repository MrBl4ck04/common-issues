---
category: "CNF"
cvss: "4.7"
---
### Protección de Memoria Insuficiente
{El host||Varios hosts} no cuenta{n||} con protecciones de seguridad suficientes contra ataques de filtración de memoria. Windows almacena contraseñas en memoria que pueden extraerse en texto claro mediante herramientas de acceso público si las siguientes configuraciones de seguridad no están habilitadas:

* Protecciones LSA
* Protecciones Wdigest
* Credential Guard

Tenga en cuenta que se requieren derechos de administrador local en el{||los} sistema{s||} para llevar a cabo este ataque. Se puede encontrar más información sobre estas protecciones en las siguientes URLs:

[https://learn.microsoft.com/en-us/windows/security/identity-protection/credential-guard/]()
[https://learn.microsoft.com/en-us/windows-server/security/credentials-protection-and-management/configuring-additional-lsa-protection]()
[https://support.microsoft.com/en-us/topic/microsoft-security-advisory-update-to-improve-credentials-protection-and-management-may-13-2014-93434251-04ac-b7f3-52aa-9f951c14b649]()
#### Impacto: Alto
Un atacante puede obtener contraseñas en texto claro desde la memoria. Si se obtienen credenciales de cuentas de dominio con altos privilegios, esto podría resultar en un compromiso total del dominio de Active Directory.
#### Probabilidad: Bajo
Las técnicas para obtener contraseñas en texto claro desde la memoria son ampliamente conocidas, y existen diversas herramientas públicas para llevar a cabo estos ataques. Sin embargo, un atacante primero necesitaría obtener privilegios de administrador local en el{||los} host{s||}.
#### Recomendación
{==OPTION==}Aplique la protección LSA creando las siguientes claves de registro con los valores correspondientes en "HKEY_LOCAL_MACHINE\System\CurrentControlSet\Control\Lsa":

* RunAsPPL=1
* DisableRestrictedAdmin=0
* DisableRestrictedAdminOutboundCreds=1

{==OPTION==}Aplique la protección Wdigest creando la clave de registro UseLogonCredential en "HKEY_LOCAL_MACHINE\System\CurrentControlSet\Control\SecurityProviders\WDigest" y establezca el valor en 0.

{==OPTION==}Habilite Windows Defender Credential Guard para proteger LSA.

Los siguientes artículos proporcionan más información sobre la prevención y detección de este tipo de ataques:

[https://attack.mitre.org/techniques/T1003/]()
[https://www.sans.org/white-papers/36780/]()

Tenga en cuenta que un atacante motivado podría ser capaz de deshabilitar estas configuraciones de protección y aún así acceder a información sensible almacenada en memoria. Por lo tanto, también se deben adoptar buenas prácticas de mantenimiento, como cerrar sesiones inactivas.
