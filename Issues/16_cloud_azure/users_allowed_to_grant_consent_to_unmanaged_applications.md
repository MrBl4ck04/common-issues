---
category: "TBA"
cvss: "TBA"
---
### Usuarios Pueden Otorgar Consentimiento a Aplicaciones No Administradas
Los usuarios pueden otorgar consentimiento a cualquier aplicación; esto significa que un usuario puede iniciar sesión en una aplicación de terceros usando sus credenciales de Azure Active Directory y otorgar a esa aplicación permisos para acceder a datos del usuario y de la organización.
#### Impacto: Alto
Los usuarios pueden iniciar sesión en aplicaciones de terceros y otorgar consentimiento para que el tercero acceda a datos del usuario y de la organización sin la supervisión ni el control de la organización. Una aplicación de terceros maliciosa también podría aprovechar esto para recopilar datos deliberadamente.
#### Probabilidad: Medio
La configuración actual del tenant permite a los usuarios iniciar sesión en cualquier aplicación de terceros y otorgar consentimiento para el acceso a datos; sin embargo, la aplicación tendría que estar diseñada de manera que deliberadamente recopile datos o contravenga las políticas organizacionales para representar un riesgo de seguridad directo.
#### Recomendación
Se recomienda requerir el consentimiento del administrador para todas las aplicaciones de terceros, con el fin de mantener el control sobre las aplicaciones a las que los usuarios pueden autenticarse mediante Azure Active Directory y los datos a los que dichas aplicaciones tienen acceso.

Para más información sobre el consentimiento de aplicaciones, consulte las siguientes URLs:

<https://docs.microsoft.com/en-gb/azure/active-directory/manage-apps/configure-user-consent>
<https://docs.microsoft.com/en-gb/azure/active-directory/manage-apps/configure-admin-consent-workflow>
