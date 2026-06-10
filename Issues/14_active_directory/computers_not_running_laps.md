---
category: "CNF"
cvss: "N/A"
---
### Equipos sin LAPS en Ejecución
Local Administrator Password Solution (LAPS) es una funcionalidad de Windows que proporciona contraseñas únicas, robustas y gestionadas automáticamente para las cuentas de administrador local en equipos unidos al dominio.

Se identificó que un gran número de sistemas dentro de la red de {==CLIENTNAME==}{s||} no hacen uso de LAPS, lo que incrementa la probabilidad de reutilización de la contraseña de administrador entre sistemas {==OPTION==}, tal como se detalla en la sección {==XREF_LOCAL_ADMIN_PW_REUSE==}.

Para más información sobre LAPS, consultar el siguiente enlace:

[https://learn.microsoft.com/en-us/windows-server/identity/laps/laps-overview]()
#### Impacto: Medio
Los equipos que no tienen la contraseña de administrador local gestionada mediante LAPS son más propensos a la reutilización de contraseñas. Un atacante que logre comprometer un sistema podría potencialmente aprovechar dicho acceso para comprometer otros equipos y moverse lateralmente a través de la red de {==CLIENTNAME==}.
#### Probabilidad: Bajo
{==OPTION If some computers have LAPS and other don't==}: Se identificó que algunos sistemas evaluados tienen LAPS habilitado. Sin embargo, se observó que muchos carecen de LAPS. Los sistemas sin LAPS tienen mayor probabilidad de reutilizar la contraseña del Administrador local.
#### Recomendación
{==OPTION If LAPS is already deployed==} Se recomienda revisar si los sistemas listados en el {==Apéndice X==} deben incorporarse al despliegue de LAPS existente. Para los sistemas donde esto no sea posible, asegurarse de que se utilicen contraseñas de administrador local únicas y robustas.
{==OPTION If No LAPS is deployed==} Considerar desplegar LAPS en todos los equipos dentro del entorno de Active Directory.

Para más información sobre el despliegue de LAPS, consultar el siguiente enlace:

[https://techcommunity.microsoft.com/t5/itops-talk-blog/step-by-step-guide-how-to-configure-microsoft-local/ba-p/2806185]()
