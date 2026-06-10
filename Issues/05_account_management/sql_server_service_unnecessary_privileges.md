---
category: "PRV"
cvss: "8.2"
---
### Privilegios Innecesarios en el Servicio de SQL Server
La{s||} instancia{s||} de SQL Server instalada{s||} en el sistema{s||} afectado{s||} {están||está} ejecutándose bajo la cuenta de dominio "{==ACCOUNT==}". {==OPTION==} Esta cuenta es miembro del grupo de seguridad de dominio privilegiado "{==GROUP==}". Como resultado, cualquier operación realizada por esta instancia o sus servicios de soporte se ejecutará con {==EITHER==} privilegios completos de nivel "Administrator"{== OR ==}los privilegios equivalentes a los del usuario de la cuenta del servicio SQL.
{==SCREENSHOT==}

{==OPTION==} También es posible explotar este problema con una cuenta de usuario de dominio con bajos privilegios cuando la instancia SQL contiene el grupo "BUILTIN\Users" {==XREFSQLSERVERLOGINUNNECESSARYPRIVILEGES==}, aprovechando el procedimiento almacenado extendido "xp_dirtree" para forzar a la instancia SQL a autenticarse ante un servidor controlado por el atacante, donde el hash Net-NTLMv2 puede ser capturado y retransmitido hacia un servidor donde la cuenta de usuario de dominio tiene privilegios administrativos. El siguiente ejemplo demuestra cómo el hash puede ser capturado de la cuenta de usuario de dominio {==DOMAINUSERNAME==} y retransmitido para autenticarse en otro servidor, cuando la firma SMB no está forzada {==XREFSMBSIGNINGNOTENFOCED==}:
{==SCREENSHOT==}
{==OPTION==} Dado que la instancia de SQL Server se ejecuta bajo la cuenta de usuario de dominio {==DOMAINUSERNAME==}, que es administrador local en varios sistemas, un atacante puede aprovechar este problema para lograr la ejecución remota de comandos.
#### Impacto: Alto
Cualquier persona que obtenga acceso administrativo a la instancia de SQL Server, a un servicio de soporte o al servidor anfitrión, obtendría rápidamente el control total sobre todo el dominio de Active Directory. Esto podría resultar en el compromiso completo del entorno organizacional.
#### Probabilidad: Bajo
Un atacante solo podría explotar este problema en combinación con otro problema, como una contraseña débil de inicio de sesión de SQL Server (véase la sección {==XREFWeakSQLLoginPassword==}), o una contraseña débil de la cuenta de "Administrador" local (véase la sección {==XREFWeakLocalAdministratorAccount==}). Un atacante también podría explotar este problema si se configuran permisos de inicio de sesión de SQL Server demasiado permisivos que permitan la ejecución del comando xp_dirtree para forzar a la cuenta de instancia del Servicio SQL a realizar autenticación Net-NTLMv2 (véase la sección {==XREFSQLServerUnnecessaryPrivilges==}).
#### Recomendación
Se recomienda revisar y reducir los privilegios asignados a esta cuenta y a los servicios de SQL Server. Existen muy pocas situaciones en las que una instancia de SQL Server requiere privilegios de nivel SYSTEM o Administrador {==UPDATE AS APPROPRIATE==}, y normalmente la cuenta local "Network Service", o una cuenta de dominio con bajos privilegios, sería suficiente.
