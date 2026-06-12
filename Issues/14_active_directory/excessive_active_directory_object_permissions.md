---
category: "AD-ACL"
cvss: "8.8"
---
### Permisos Excesivos sobre Objetos de Active Directory (ACL Abuse)
Se identificaron objetos de Active Directory (cuentas de usuario, grupos o equipos) que tienen asignados permisos excesivos sobre otros objetos del directorio, como `GenericWrite`, `WriteDACL`, `WriteOwner` o `AllExtendedRights`. Estos permisos permiten a un atacante que comprometa la cuenta con dichos privilegios modificar atributos sensibles de otros objetos, incluyendo el restablecimiento de contraseñas, la adición de miembros a grupos privilegiados o la modificación de las ACL del propio objeto para obtener control total.

Permisos identificados:
{==LISTOFPERMISSIONS - e.g.: DOMAIN\user1 tiene GenericWrite sobre DOMAIN\AdminGroup==}

{==PROOF OF CONCEPT - e.g., BloodHound path showing privilege escalation route==}
#### Impacto: Alto
Un atacante que comprometa una cuenta con permisos `GenericWrite` o `WriteDACL` sobre un grupo privilegiado podría añadirse a sí mismo (o a otra cuenta bajo su control) como miembro de dicho grupo, escalando privilegios hasta Domain Admin. Con `WriteOwner`, podría tomar posesión del objeto y luego otorgarse los permisos necesarios para modificarlo completamente.
#### Probabilidad: Alto
La explotación de ACLs mal configuradas en Active Directory es una técnica bien documentada y ampliamente utilizada en ejercicios de Red Team y ataques reales. Herramientas como BloodHound, PowerView y Impacket facilitan tanto la enumeración de estas ACLs como su explotación. Una vez que un atacante obtiene acceso inicial a la red, la enumeración de ACLs es uno de los primeros pasos en la fase de post-explotación.
#### Recomendación
Se recomienda auditar las ACLs de todos los objetos de Active Directory, prestando especial atención a cuentas de servicio, usuarios estándar y grupos que tengan permisos delegados sobre objetos sensibles. Utilizar herramientas como BloodHound o el módulo `Get-ACL` de PowerShell para identificar permisos excesivos. Aplicar el principio de mínimo privilegio, asignando únicamente los permisos necesarios para cada función. Documentar y revisar periódicamente cualquier delegación de permisos en el directorio.

Véase el siguiente recurso de SpecterOps para más información sobre ACL abuse en Active Directory:

[https://specterops.io/assets/resources/an_ace_up_the_sleeve.pdf]()
