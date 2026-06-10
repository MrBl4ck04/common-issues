---
category: "CNF"
cvss: "6.5"
---
### Cuentas Privilegiadas con Protección Insuficiente
{==OPTION_NOT_PROTECTED==} Se observó que las cuentas de dominio sensibles, como los administradores de dominio, no son miembros del grupo de seguridad "Protected Users".

El grupo "Protected Users" fue diseñado para mejorar la seguridad de las cuentas con altos privilegios contra ataques de robo de credenciales. Los miembros de este grupo se benefician de protecciones no configurables, que incluyen:
- Deshabilitar el uso de autenticación NTLM, autenticación Digest o CredSSP, lo que evita que las credenciales en texto claro sean almacenadas en caché.
- Eliminar la posibilidad de inicio de sesión sin conexión.
- Garantizar que los tipos de cifrado DES o RC4 no se utilicen durante la preautenticación de Kerberos.
- Restringir que los miembros sean delegados mediante delegación no restringida o restringida de Kerberos.
- Limitar la renovación de los Tickets de Concesión de Tickets (TGT) de Kerberos más allá de la duración inicial de cuatro horas.

Al restringir el uso de la autenticación NTLM, el grupo "Protected Users" proporciona defensa contra ataques de retransmisión NTLM {==(see section XREF_Broadcast_protocol)==}. Además, evitar la delegación para los miembros de este grupo protege contra vulnerabilidades de delegación de Kerberos {==(see section XREF_delegation_issue)==}.

{==OPTION_NOT_DELEGATED==} Además, se observó que algunas cuentas sensibles no estaban marcadas como "La cuenta es confidencial y no se puede delegar". Cuando se establece este indicador, se impide la delegación y la suplantación de las cuentas configuradas. Para más detalles, visitar el siguiente enlace.

[https://learn.microsoft.com/en-us/windows-server/security/credentials-protection-and-management/protected-users-security-group#BKMK_HowItWorks]()
#### Impacto: Medio
Un atacante podría explotar este problema para realizar escalada de privilegios dentro de un entorno de Active Directory. Esto podría resultar en el compromiso total del dominio, dado que existen múltiples vulnerabilidades en la autenticación NTLM y la delegación de Kerberos que permiten a los atacantes apuntar a los administradores de dominio.
#### Probabilidad: Medio
Los problemas de seguridad en la delegación de Kerberos y la autenticación NTLM son inherentes al diseño y, por tanto, son ampliamente conocidos. Sin embargo, un atacante necesitaría explotar otra vulnerabilidad en Active Directory para aprovecharse de este problema.
#### Recomendación
Se recomienda revisar las cuentas sensibles, como los administradores de dominio, y considerar agregarlas al grupo "Protected Users", así como habilitar el indicador "La cuenta es confidencial y no se puede delegar" para prevenir la delegación.

Tenga en cuenta que la cuenta de Administrador predeterminada puede ser delegada e suplantada incluso si es miembro del grupo Protected Users. Se sugiere marcar dicha cuenta como "Confidencial y no se puede delegar". Para obtener más información, visitar el siguiente enlace:

[https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/how-to-configure-protected-accounts]()
