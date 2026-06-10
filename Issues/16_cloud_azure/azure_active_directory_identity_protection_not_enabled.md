---
category: "CNF"
cvss: "N/A"
---
### Azure Active Directory Identity Protection No Habilitado
Azure Active Directory Identity Protection es una función disponible en Azure que puede ayudar a proteger cuentas de usuario, servicios y sistemas. La función puede detectar cuentas comprometidas, inicios de sesión desde dispositivos infectados, inicios de sesión simultáneos desde ubicaciones geográficamente distantes que podrían indicar un compromiso de cuenta, e inicios de sesión desde ubicaciones desconocidas o sospechosas.

Se encontró que {==user risk, sign-in risk and MFA registration policies==} no estaban aplicadas, como se muestra en las capturas de pantalla a continuación:

{==ADD EXAMPLES WITH SCREENSHOTS==}
#### Impacto: Medio
La falta de monitoreo protector significa que la actividad sospechosa podría no ser identificada de manera oportuna. Esto podría resultar en que los ataques no sean detectados.
#### Probabilidad: Bajo
{==Currently most of the Azure portal users use on-premises Active Directory rather than Azure Active Directory.==}OR{==All users have multifactor authentication enforced and receive regular security awareness training.==}
#### Recomendación
Se recomienda aplicar las políticas de riesgo de Azure Active Directory Identity Protection. Consulte el siguiente artículo de Microsoft para obtener más información:

[https://learn.microsoft.com/en-gb/azure/active-directory/identity-protection/overview-identity-protection]()
