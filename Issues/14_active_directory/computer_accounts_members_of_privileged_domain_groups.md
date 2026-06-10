---
category: "PRV"
cvss: "8.3"
---
### Cuentas de Equipo Miembros de Grupos de Dominio Privilegiados
Una revisión del grupo {==PRIVILEGEDDOMAINGROUP==} reveló que contiene varias cuentas de equipo:

{==COMPUTERACCOUNTS==}

Se encontró que el grupo {==PRIVILEGEDDOMAINGROUP==} forma parte del grupo de administradores locales en un gran número de sistemas; sin embargo, este grupo contiene cuentas de equipo que pueden ser aprovechadas por un atacante para autenticarse en sistemas con privilegios administrativos.
#### Impacto: Alto
Un atacante que explote una cuenta de equipo, ya sea obteniendo una contraseña del registro LSA secrets de Windows o retransmitiendo hashes de cuenta {==XREFNTLMRELAY==}, puede obtener acceso administrativo en un gran número de estaciones de trabajo dentro del entorno de {==CLIENTNAME==}.
#### Probabilidad: Medio
Varias cuentas de equipo forman parte de un grupo de dominio privilegiado con acceso de administrador local en un gran número de equipos en todo el entorno de {==CLIENTNAME==} {==XREFLOCALADMINGROUP==}. Esto podría ser una práctica habitual dentro de {==CLIENTNAME==} y, como tal, es probable que se agreguen más cuentas de equipo a grupos de dominio privilegiados con el tiempo.
#### Recomendación
Se recomienda revisar los grupos de dominio privilegiados actuales, como el grupo {==EXAMPLEGROUP==}, y eliminar las cuentas de equipo reemplazándolas por cuentas de servicio en dichos grupos para reducir los privilegios requeridos por los servicios. Si es necesario incluir cuentas de equipo en estos grupos de dominio, considerar habilitar la opción "La cuenta es confidencial y no se puede delegar" para estas cuentas, con el fin de garantizar que las credenciales de autenticación no sean retransmitidas a sistemas controlados por atacantes. Para más información, consultar el siguiente artículo:

[https://learn.microsoft.com/en-gb/archive/blogs/poshchap/security-focus-analysing-account-is-sensitive-and-cannot-be-delegated-for-privileged-accounts]()
