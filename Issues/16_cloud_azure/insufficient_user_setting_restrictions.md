---
category: "CNF"
cvss: "N/A"
---
### Restricciones Insuficientes en la Configuración de Usuarios
La configuración actual permite a los usuarios estándar de Azure AD {==register new applications, to connect their work accounts to LinkedIn and to also access the Azure AD administration portal==}, como se muestra en la configuración a continuación:

{==SCREENSHOT==}
#### Impacto: Medio
{==IF Azure AD Admin Portal==}Los usuarios estándar podrán autenticarse y acceder al portal de administración de Azure AD. Esto podría derivar en ataques adicionales en caso de existir una vulnerabilidad en el portal que permita a usuarios acceder a funcionalidades o datos no autorizados. {==IF register new applications==}Adicionalmente, las aplicaciones maliciosas instaladas por usuarios podrían potencialmente acceder a datos sensibles del tenant o ejecutar acciones maliciosas, lo que podría derivar en ataques adicionales. {==IF LinkedIn==}Además, la integración con LinkedIn podría exponer datos y funcionalidades que podrían utilizarse para facilitar ataques de ingeniería social.
#### Probabilidad: Bajo
{==OPTION==}Aunque los usuarios estándar pueden iniciar sesión en el portal de administración de Azure, se requerirían otros privilegios para realizar acciones como modificar o eliminar datos de Azure AD y aplicaciones de Microsoft 365. {==OPTION==}LinkedIn es un sitio de redes profesionales y redes sociales ampliamente utilizado en el que varios empleados de {==CLIENTNAME==} tienen perfiles. Sin embargo, los usuarios tendrían que vincular manualmente las cuentas y otorgar consentimiento para el intercambio de datos.
#### Recomendación
{==OPTION==}Se recomienda considerar restringir el acceso al portal de administración de Azure únicamente a usuarios con privilegios.

{==OPTION==}El registro de nuevas aplicaciones por parte de usuarios estándar no debería estar permitido a menos que exista una justificación de negocio muy clara y se dispongan de controles de seguridad robustos.

Para más información, consulte la siguiente URL:

[https://learn.microsoft.com/en-us/azure/active-directory/develop/how-applications-are-added#who-has-permission-to-add-applications-to-my-azure-ad-instance]()

{==OPTION==}Además, revisar el requisito de permitir conexiones de cuentas de LinkedIn y restringirlas a un grupo de usuarios seleccionado si es necesario. Si se requiere, asegurarse de que los usuarios reciban capacitación de concientización y que cualquier intercambio de datos esté respaldado por políticas definidas.
