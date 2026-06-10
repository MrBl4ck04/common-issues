---
category: "PRV"
cvss: "7.8"
---
### Permisos Inseguros en Archivos de Servicio
Una revisión de los servicios en ejecución en una muestra de servidor{es||} y estacion{es||} de trabajo identificó que algunos servicios y ejecutables tienen permisos de acceso permisivos en el{||los} host{s||} anteriores. El {==built-in==} "{==GROUP==}" tiene permisos completos sobre los siguientes ejecutables.

{==Table==}
{==|Host|Executatble Path|Used by Service==}

Por lo tanto, un usuario con bajos privilegios podría modificar o sobrescribir estos ejecutables, permitiéndole ejecutar código malicioso cuando los servicios se reinicien. {==OPTION1==} Si los servicios se ejecutan bajo la cuenta "NT AUTHORITY\SYSTEM", el código se ejecutará con permisos administrativos, otorgando al atacante control total sobre el{||los} host{s||} afectado{s||}. {==OPTION2==} Dado que estos servicios se ejecutan bajo privilegios de SYSTEM, el código se ejecutará con permisos administrativos, otorgando al atacante control total sobre el{||los} host{s||} afectado{s||}.
#### Impacto: Alto
Un atacante con acceso al{||los} host{s||} afectado{s||} {==may be able to/could==} escalar sus privilegios en el sistema local. Si se obtiene acceso administrativo, el atacante podría intentar otros exploits, como recuperar credenciales de usuarios de dominio almacenadas en caché, con el objetivo de comprometer el dominio.
#### Probabilidad: Bajo
Un atacante primero necesitará obtener o haber obtenido acceso al{||los} sistema{s||} anterior{es||} para explotar este hallazgo.
#### Recomendación
Se recomienda revisar los permisos de los archivos de servicio y restringir los permisos de escritura y control total únicamente a los responsables del mantenimiento del software. Además, se deben revisar y reducir los privilegios asignados a estos servicios. Existen muy pocas situaciones en las que los servicios requieran permisos privilegiados como "LocalSystem"; en general, la cuenta local "Network Service", o una cuenta de dominio con bajos privilegios, será suficiente.
