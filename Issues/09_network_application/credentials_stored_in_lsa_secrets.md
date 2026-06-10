---
category: "TBA"
cvss: "TBA"
---
### Credenciales Almacenadas en Secretos LSA
Se identificaron varios hosts que ejecutan servicios de Windows bajo el contexto de cuentas de dominio. Windows almacena las credenciales cifradas de estas cuentas en el registro, denominadas comúnmente secretos LSA. Sin embargo, un atacante con derechos de administrador local puede extraerlas y descifrarlas.

Se puede encontrar más información sobre los secretos LSA en el siguiente artículo:

[https://learn.microsoft.com/en-us/windows-server/security/credentials-protection-and-management/credentials-protection-and-management#lsa-protection]()

Cabe señalar que las siguientes credenciales de {==domain administrator==} se encontraron almacenadas en los secretos LSA.

{==XREF_TABLE==}

{==OPTION==}Para un listado completo de las credenciales extraídas de los secretos LSA, consulte {==JOBREF==} - Hoja de hallazgos de la prueba de penetración de red interna.
#### Impacto: Alto
Un atacante puede obtener contraseñas en texto claro de los secretos LSA, posiblemente de cuentas de dominio con altos privilegios, lo que podría resultar en un compromiso total del dominio de Active Directory.
#### Probabilidad: Bajo
La técnica para obtener contraseñas en texto claro de los secretos LSA es ampliamente conocida, y existen diversas herramientas públicas para llevar a cabo este ataque. Sin embargo, un atacante primero necesitaría obtener privilegios de administrador local en los sistemas afectados.
#### Recomendación
Se recomienda utilizar cuentas de servicio integradas en lugar de cuentas con altos privilegios para ejecutar servicios de Windows. Se puede encontrar más información en el siguiente artículo:

[https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/understand-service-accounts]()

{==OPTION==}También se recomienda cambiar la contraseña de las cuentas que fueron extraídas de los secretos LSA.
