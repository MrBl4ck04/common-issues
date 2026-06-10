---
category: "UPD"
cvss: "TBC"
---
### Servidores SQL con Actualizaciones Pendientes
Las instancias de SQL Server listadas a continuación no tienen aplicadas las últimas actualizaciones. A continuación se indican la versión actual, la última versión disponible y la versión de SQL Server.

{==TABLE==}
|Host     |Release|Build     |Installed SP|Latest SP|
|---------|-------|----------|------------|---------|
|127.0.0.1|2008 R2|10.50.2500|RTM         |SP2      |
{==END TABLE==}
#### Impacto: Medio
Existen varios problemas de seguridad conocidos que afectan a versiones anteriores de Microsoft SQL Server, los cuales han sido abordados posteriormente en service packs y actualizaciones de seguridad.
#### Probabilidad: Medio
Las vulnerabilidades de seguridad existentes están relacionadas más probablemente con la escalada de privilegios local —lo que requeriría credenciales válidas en la instancia de SQL Server {==(véase la sección XREF)==}— o con vulnerabilidades de denegación de servicio.
#### Recomendación
Se recomienda asegurarse de que se apliquen los últimos service packs y actualizaciones de seguridad de SQL Server. Una lista de versiones de SQL Server con enlaces a las actualizaciones pertinentes se mantiene en la siguiente URL:

[https://docs.microsoft.com/en-us/sql/database-engine/install-windows/latest-updates-for-microsoft-sql-server?view=sql-server-ver15]()
