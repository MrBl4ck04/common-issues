---
category: "PRV"
cvss: "8.2"
---
### Privilegios Innecesarios en Inicio de Sesión de SQL Server
Los inicios de sesión de SQL Server que se muestran a continuación son miembros del rol privilegiado "{==sysadmin==}" en la instancia de SQL Server. Como resultado, estos inicios de sesión pueden utilizarse para acceder a cualquier dato en cualquier base de datos de la instancia de SQL Server, y también pueden ejecutar comandos del sistema operativo en el contexto de la cuenta del servicio de SQL Server. {==OPTION==} Tenga en cuenta que estos inicios de sesión son utilizados por varias aplicaciones web {==internas==}.

HOST
IP
SYSADMIN
{==HOST==}
{==IP==}
{==USERS==}

Tenga en cuenta que las credenciales de estas cuentas fueron almacenadas en texto claro en varios archivos de configuración ({==véase la sección XREFConfigPasswords==}) y que el servicio se ejecutaba en el contexto de una cuenta con privilegios de nivel "Administrator" completos sobre todo el dominio de Active Directory {==DOMAINNAME==}.

{==OPTION==} Nótese también que la ejecución de comandos del sistema operativo estaba habilitada en la instancia de base de datos, lo que sugiere que esta funcionalidad es utilizada con frecuencia, o que la instancia de SQL Server no ha sido configurada de forma segura.

{==OPTION==} Las instancias de SQL Server listadas a continuación también están configuradas con el grupo BUILTIN\Users, lo que permite a los usuarios de dominio derechos de inicio de sesión, además de ejecutar procedimientos almacenados extendidos como "xp_dirtree" o "xp_cmdshell", que pueden aprovecharse para explotar las cuentas de servicio de SQL (véase la sección {==XREFSQLServerServiceUnnecessaryPrivileges==}).
#### Impacto: Alto
Un atacante que se autentique exitosamente en esta instancia de SQL Server podría ejecutar comandos del sistema operativo, acceder o modificar datos potencialmente sensibles, o causar una denegación de servicio eliminando o apagando bases de datos. Esto podría resultar en el compromiso total del servidor y del dominio. {==OPTION==} Adicionalmente, un atacante podría ejecutar procedimientos almacenados de SQL como "xp_dirtree" o "xp_cmdshell" para forzar a las instancias de SQL Server a autenticarse ante sistemas controlados por el atacante.
#### Probabilidad: Medio
Un atacante necesitaría obtener las credenciales de estas cuentas. Esto puede lograrse utilizando contraseñas encontradas en una de las carpetas compartidas ({==véase la sección XREFShareAccessControl==}), o explotando una vulnerabilidad en el servidor anfitrión, como una contraseña débil de inicio de sesión de SQL Server o una contraseña débil de la cuenta de Administrador local ({==véase la sección XREFLocalAdminPassword==}).
#### Recomendación
Se recomienda evitar el uso de cuentas privilegiadas, como los miembros del rol "{==sysadmins==}", utilizando en su lugar cuentas con bajos privilegios que solo tengan acceso a los datos que requieren. {==OPTION==} Adicionalmente, considere deshabilitar el soporte para la ejecución de comandos del sistema operativo en la instancia de SQL Server. Tenga en cuenta que un atacante con acceso suficiente puede frecuentemente volver a habilitarla. {==OPTION==} Elimine el grupo "BUILTIN\Users" de la instancia de SQL Server, o restrinja el acceso a procedimientos almacenados extendidos como "xp_dirtree" o "xp_cmdshell".
