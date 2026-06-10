---
category: "TBA"
cvss: "TBA"
---
### Configuración de Invitados Excesivamente Permisiva
La configuración actual de invitados es excesivamente permisiva ya que permite a cualquier usuario, incluidos otros usuarios invitados, invitar usuarios como invitados al tenant, como se muestra a continuación:

<https://portal.azure.com/#blade/Microsoft_AAD_IAM/CompanyRelationshipsMenuBlade/Settings>
{==SCREENSHOT==}
#### Impacto: Medio
Permitir que los usuarios inviten a invitados sin interacción con el soporte de TI puede resultar en la creación de cuentas de usuario que no cumplan con los estándares empresariales o los procesos de control de cambios. Las cuentas de invitado creadas sin interacción con el soporte de TI pueden tener privilegios excesivos y acceso inapropiado a objetos del directorio del tenant y recursos.
#### Probabilidad: Medio
Es trivial para los usuarios invitar a otros usuarios como invitados y puede que no sean conscientes de las consecuencias de hacerlo. Sin embargo, por defecto, el acceso de los usuarios invitados estará limitado a menos que se otorguen permisos adicionales a través de la pertenencia a grupos o roles.
#### Recomendación
Se recomienda considerar impedir que los usuarios inviten a invitados, o alternativamente restringir las invitaciones de invitados a un grupo de usuarios autorizados. Más información sobre cómo restringir las invitaciones de invitados está disponible en la siguiente URL:

<https://docs.microsoft.com/en-us/azure/active-directory/external-identities/delegate-invitations>
