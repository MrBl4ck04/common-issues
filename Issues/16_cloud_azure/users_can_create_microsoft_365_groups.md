---
category: "CNF"
cvss: "N/A"
---
### Los Usuarios Pueden Crear Grupos de Microsoft 365
Se permite a los usuarios crear grupos de Microsoft 365, como se muestra a continuación:

<https://entra.microsoft.com/#view/Microsoft_AAD_IAM/GroupsManagementMenuBlade/~/General/menuId/General>
{==SCREENSHOT==}

Al crear un grupo de Microsoft 365, generalmente se aprovisionan varios recursos, incluyendo sitios de SharePoint, grupos de Teams y buzones de Exchange. Los siguientes ejemplos muestran varios sitios de SharePoint que han sido creados por usuarios y pueden ser inapropiados:

{==EXAMPLES==}
#### Impacto: Bajo
Permitir que los usuarios creen grupos sin interacción con el soporte de TI puede resultar en la creación de recursos que no cumplan con los estándares empresariales o los procesos de control de cambios. La creación de un gran número de grupos también puede aumentar la carga administrativa de gestionar el tenant.
#### Probabilidad: Medio
Es trivial para los usuarios crear grupos de Microsoft 365 y puede que no sean conscientes de las consecuencias de la creación de recursos adicionales al crear grupos en aplicaciones como Teams o Planner. Durante la revisión, se identificaron varios grupos con nombres que podrían indicar que son inapropiados.
#### Recomendación
Se recomienda considerar impedir que los usuarios creen grupos de Microsoft 365, o alternativamente restringir la creación de grupos a un grupo de usuarios autorizados. Más información sobre cómo restringir la creación de grupos está disponible en la siguiente URL:

<https://docs.microsoft.com/en-us/microsoft-365/solutions/manage-creation-of-groups>
