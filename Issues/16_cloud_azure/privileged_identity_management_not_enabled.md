---
category: "TBA"
cvss: "TBA"
---
### Privileged Identity Management No Habilitado
{==ONLY Report if Azure AD P2 License==}La inspección del tenant reveló que Azure Privileged Identity Management no estaba habilitado. Privileged Identity Management ofrece las siguientes funcionalidades:

* Proporcionar acceso privilegiado justo a tiempo a los recursos de Azure AD y Azure.
* Asignar acceso limitado en el tiempo a los recursos mediante fechas de inicio y fin.
* Requerir aprobación para activar roles con privilegios.
* Aplicar autenticación multifactor para activar cualquier rol.
* Utilizar justificaciones para comprender por qué los usuarios desean escalar sus privilegios.
* Recibir notificaciones cuando se activan roles con privilegios.
* Realizar revisiones de acceso para verificar que los usuarios aún requieren los roles asignados.
* Descargar el historial de auditoría para auditorías internas o externas.
* Previene la eliminación del último rol de Administrador Global activo.
#### Impacto: Alto
Un atacante podría potencialmente obtener permisos administrativos en el tenant de Azure y lanzar ataques adicionales contra la organización. Esto afectaría la integridad, confidencialidad y disponibilidad de la información en el entorno.
#### Probabilidad: Bajo
Un atacante necesitaría comprometer una cuenta administrativa para poder explotar esta debilidad. {==OPTION==}Sin embargo, se observó que la autenticación multifactor estaba habilitada.
#### Recomendación
Se recomienda considerar habilitar y configurar Privileged Identity Management en Azure. Para más información, consulte la siguiente documentación de Microsoft:

<https://docs.microsoft.com/en-us/azure/active-directory/privileged-identity-management/pim-configure>
