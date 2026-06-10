---
category: "{==APP-CNF/CNF==}"
cvss: "5.3"
---
### Divulgación Remota de Versión de SQL Server mediante Consulta UDP
La{s||} instancia{s||} de Microsoft SQL Server en el sistema{s||} afectado{s||} {tiene||tienen} habilitado el servicio SQL Server Browser, lo que permite a un atacante consultar información de versión enviando una solicitud de ping SQL al servidor a través del puerto UDP 1434.

A continuación se muestra un ejemplo de la información devuelta por una solicitud de ping SQL al host {==HOST==}:

{==HOSTNAME==}
```
ServerName   : EXAMPLE
InstanceName : MSSQLSERVER
IsClustered  : No
Version      : 9.00.5000.00
tcp          : 1433
np           : \\HOSTNAME\pipe\sql\query
```

La información de versión devuelta por esta consulta ya no se actualiza cuando se instalan actualizaciones de SQL Server, por lo que puede no reflejar la versión real instalada.

Tenga en cuenta que el puerto UDP 1434 también se utiliza para gestionar el mapeo de múltiples instancias de SQL Server en el mismo equipo.
#### Impacto: Bajo
Se expone información innecesaria del sistema que podría ayudar a un atacante a explotar otras vulnerabilidades. Esto podría resultar en la facilitación de ataques adicionales contra el servidor.
#### Probabilidad: Medio
Esta información puede obtenerse rápidamente mediante una solicitud de ping UDP a SQL Server. SQL Server Management Studio y las utilidades de línea de comandos relacionadas incluyen la capacidad de realizar esto de forma nativa.
#### Recomendación
Se recomienda deshabilitar el servicio SQL Browser en los sistemas que solo cuentan con una única instancia de SQL Server. Si esto no es posible, actualizar las reglas del firewall local para restringir el acceso al puerto UDP 1434. El siguiente artículo de TechNet contiene más información:

[https://docs.microsoft.com/en-gb/sql/tools/configuration-manager/sql-server-browser-service]()
