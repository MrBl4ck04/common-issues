---
category: "PRV"
cvss: "N/A"
---
### Gestión de Privilegios Potencialmente Insuficiente
{==OPTION==}La inspección del portal de Azure reveló que casi todos los usuarios tienen otorgados privilegios de administrador de suscripción y de administrador de recursos.

{==OPTION==}La inspección del portal de Azure reveló que la mayoría de los usuarios tienen asignados permisos de "Propietario" o "Colaborador", aunque esto puede no ser estrictamente necesario. Además, algunos de ellos tienen permisos de "Administrador Global" en los recursos de Azure Active Directory, como se muestra a continuación:

{==TABLE |Name|Owner|Contributor|Global Administrator|==}
#### Impacto: Alto
Un atacante que comprometa recursos asignados a estos roles podría escalar sus privilegios para obtener acceso administrativo al entorno de Azure. Esto podría permitirle tomar el control total del entorno y los datos de los clientes.
#### Probabilidad: Bajo
Un atacante primero necesitaría comprometer un recurso asignado a estos roles mediante una vulnerabilidad diferente u obtener acceso con bajos privilegios a la Consola de Administración de Azure.
#### Recomendación
Se recomienda realizar auditorías periódicas de los derechos de acceso de los usuarios para evitar que se otorguen permisos inapropiados a las cuentas. Los privilegios deben asignarse siguiendo el principio de privilegio mínimo. Para más información sobre el control de acceso basado en roles de Azure, consulte los siguientes artículos:

[https://docs.microsoft.com/en-us/azure/role-based-access-control/overview]()
[https://docs.microsoft.com/en-us/azure/role-based-access-control/role-assignments-portal]()

Para los recursos de Azure AD, considere crear una tarea periódica de revisión de control de acceso en el portal de Azure. Más información puede encontrarse en la siguiente URL:

[https://docs.microsoft.com/en-us/azure/active-directory/governance/access-reviews-overview]()
