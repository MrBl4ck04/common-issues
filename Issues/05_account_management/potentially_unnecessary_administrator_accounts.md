---
category: "PRV"
cvss: "N/A"
---
### Cuentas de Administrador Potencialmente Innecesarias
El dominio {==DOMAINNAME==} tiene varias cuentas de usuario que son miembros de los grupos de seguridad altamente privilegiados "{==Administrators==}", "{==Domain Admins==}" o "{==Enterprise Admins==}", y que pueden no ser apropiadas. Estos usuarios se listan a continuación con sus membresías de grupo relevantes:

Username
Administrator
Domain Admin
Enterprise Admin
{==USER1r==}
{==X==}
{==X==}
{==X==}
{==USER2==}
{==X==}
{==X==}
#### Impacto: Alto
Un gran número de cuentas privilegiadas incrementa significativamente la probabilidad de compromiso del dominio, además de aumentar considerablemente la carga administrativa del mantenimiento del dominio de Active Directory. Esto podría resultar en el compromiso total del entorno en caso de que alguna de estas cuentas sea vulnerada.
#### Probabilidad: Medio
Las cuentas con privilegios aún requerirían contraseñas débiles para ser comprometidas. {==OPTION==} Esto fue observado en el caso de varias cuentas.
#### Recomendación
Se recomienda asegurarse de que se realicen auditorías regulares de la membresía de grupos de seguridad y de los derechos de acceso de los usuarios, con el fin de prevenir que se otorguen permisos inapropiados a las cuentas de usuario.
