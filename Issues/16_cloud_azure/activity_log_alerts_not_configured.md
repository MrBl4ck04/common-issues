---
category: "TBA"
cvss: "TBA"
---
### Alertas de Registro de Actividad No Configuradas
No se han configurado alertas personalizadas del Registro de Actividad para monitorear y alertar sobre acciones privilegiadas o sensibles que se realicen en el tenant.

El CIS Microsoft Azure Foundations Benchmark recomienda configurar alertas para los siguientes eventos:

* Crear asignación de política
* Eliminar asignación de política
* Crear o actualizar grupo de seguridad de red
* Eliminar grupo de seguridad de red
* Crear o actualizar regla de grupo de seguridad de red
* Eliminar regla de grupo de seguridad de red
* Crear o actualizar solución de seguridad
* Eliminar solución de seguridad
* Crear, actualizar o eliminar regla de firewall de SQL Server

Tenga en cuenta que los eventos para los cuales se deben configurar alertas varían entre organizaciones y depende de los servicios y recursos específicos en uso dentro del tenant.
#### Impacto: Medio
Acciones privilegiadas o sensibles podrían realizarse dentro del tenant, ya sea por un actor malicioso o fuera de los procesos normales de control de cambios, y podrían no ser detectadas debido a la falta de alertas. Esto también podría resultar en que un compromiso del tenant pase desapercibido.
#### Probabilidad: Bajo
Un atacante primero necesitaría comprometer el tenant para explotar este problema.
#### Recomendación
Se recomienda revisar las alertas disponibles en Activity Monitor y configurar alertas apropiadas cuando se realicen acciones sensibles o privilegiadas. Puede encontrar más información sobre las alertas de Activity Monitor en el siguiente enlace:

<https://docs.microsoft.com/en-us/azure/azure-monitor/alerts/activity-log-alerts>
