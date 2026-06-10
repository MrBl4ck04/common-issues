---
category: "CNF"
cvss: "7.6"
---
### Delegación Kerberos Restringida Habilitada
La delegación restringida de Kerberos permite que una cuenta de dominio acceda a una lista específica de servicios en nombre de otro usuario del dominio mediante suplantación. Para configurar una cuenta para delegación restringida, es necesario crear un Service Principal Name (SPN) para dicha cuenta. La delegación restringida está regulada por el atributo "msDS-AllowedToDelegateTo".

Para suplantar exitosamente otra cuenta mediante delegación restringida, se deben realizar dos pasos importantes:
- Service for user to self (S4U2Self): La cuenta configurada para delegación restringida solicita un Service Ticket (TGS) en nombre del usuario suplantado para su propio SPN.
- Service for user to proxy (S4U2Proxy): La cuenta configurada para delegación suministra el ticket obtenido mediante S4U2Self al Key Distribution Center (KDC) y solicita otro TGS en nombre del usuario suplantado. El KDC verifica si el ticket obtenido mediante S4U2Self tiene el flag "Forwardable" establecido y si el usuario que solicita el ticket tiene realmente permitido realizar la delegación. Si ambas verificaciones son exitosas, el KDC emite el TGS al usuario suplantado para el servicio solicitado.

Esto significa que si un atacante compromete una cuenta configurada con delegación restringida, muy probablemente podrá tomar el control total de cualquier host al que esta cuenta tenga permitido delegar.

Por ejemplo, la cuenta {==COMPUTER==}{==USER==} "{==ACCOUNT==}" tiene habilitada la delegación restringida y puede acceder a varios servicios en nombre de cualquier usuario del dominio. La lista de servicios a los que esta cuenta puede acceder está incluida en su propiedad "msDS-AllowedToDelegateTo", como se muestra a continuación:

$ Get-ADUser {==ACCOUNT==} -Properties msDS-AllowedToDelegateTo | Select-Object -ExpandProperty msDS-AllowedToDelegateTo
{==OPTION==}$ Get-ADComputer {==ACCOUNT==} -Properties msDS-AllowedToDelegateTo | Select-Object -ExpandProperty msDS-AllowedToDelegateTo
```
{==COMMAND OUTPUT==}
{==Highlight all the hosts within the SPNs listed==}
```

Por lo tanto, si un atacante compromete la cuenta "{==ACCOUNT==}", podrá tomar el control total de cualquiera de los hosts resaltados anteriormente, como {==HOSTNAME==}.

Delegación Restringida Basada en Recursos (RBCD) {==Underline this title==}
Otro tipo de delegación restringida es la delegación restringida basada en recursos, que gestiona qué cuentas pueden acceder a los recursos de un equipo en nombre de otras cuentas mediante suplantación. Esto está controlado por el atributo "msDS-AllowedToActOnBehalfOfOtherIdentity" de una cuenta de equipo. Si un atacante puede modificar este atributo, podrá tomar el control total del equipo configurado para RBCD. Nótese que cualquier cuenta de dominio puede modificar su propio atributo "msDS-AllowedToActOnBehalfOfOtherIdentity" y habilitar RBCD. Esta es una diferencia significativa respecto a otras formas de delegación, que solo pueden ser habilitadas o modificadas por administradores de dominio.

Para explotar este problema, un atacante necesitaría tener acceso de escritura, por ejemplo debido a Listas de Control de Acceso Discrecional (DACLs) mal configuradas en las propiedades de la cuenta de equipo, o tomar control de la propia cuenta de equipo, principalmente mediante ataques de retransmisión NTLM. Esto puede realizarse, por ejemplo, aprovechando protocolos de difusión y ataques de retransmisión NTLM, el protocolo remoto del sistema de impresión o el exploit PetitPotam (véase las secciones {==XREF_RELEVANT_ISSUES==}).

La delegación restringida basada en recursos también puede configurarse en controladores de dominio, por lo que si un atacante puede explotarla, obtendrá acceso administrativo al controlador de dominio en sí y, por lo tanto, a toda la infraestructura.

Las fallas críticas de seguridad encontradas en la delegación de Kerberos están completamente documentadas en la siguiente publicación:

[https://shenaniganslabs.io/2019/01/28/Wagging-the-Dog.html]()

{==OPTION==} Nótese que {==la delegación restringida/la delegación restringida basada en recursos==} no se observó en uso dentro del dominio {==DOMAIN==}.
#### Impacto: Alto
Este problema puede explotarse para realizar escalada de privilegios dentro de un entorno de Active Directory, lo que en ciertos casos puede llevar al compromiso total del dominio.
#### Probabilidad: Medio
Los problemas de seguridad en la delegación de Kerberos son inherentes al diseño y, por lo tanto, son bien conocidos. Sin embargo, un atacante necesitará explotar otra vulnerabilidad en Active Directory para aprovecharse de este problema.
#### Recomendación
{==OPTION==} Se recomienda garantizar que las cuentas con permiso de delegación estén configuradas de acuerdo con el principio de mínimo privilegio y con frases de contraseña únicas y robustas generadas automáticamente. Nótese que Microsoft también ofrece la posibilidad de gestionar cuentas mediante el uso de group Managed Service Accounts (gMSA), que tienen una contraseña robusta y única que cambia periódicamente. Tenga en cuenta que la funcionalidad RBCD solo está disponible en Windows Server 2012 y versiones más recientes. Más información puede encontrarse en la siguiente URL:

[https://docs.microsoft.com/en-us/windows-server/security/kerberos/kerberos-constrained-delegation-overview]()

El abuso de la delegación de Kerberos puede mitigarse parcialmente agregando cuentas de usuario sensibles, como el administrador de dominio, al grupo "Protected Users" y marcándolas como "La cuenta es confidencial y no se puede delegar" (véase la sección {==XREF_PRIVILEGED_USERS_NOT_PROTECTED==}). Esto evitará cualquier suplantación de dicha cuenta mediante delegación. Más información puede encontrarse en la siguiente URL.

[https://docs.microsoft.com/en-us/windows-server/identity/ad-ds/manage/how-to-configure-protected-accounts]()
