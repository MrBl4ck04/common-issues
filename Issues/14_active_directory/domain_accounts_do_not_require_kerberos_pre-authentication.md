---
category: "CNF"
cvss: "7.5"
---
### Cuentas de Dominio sin Requisito de Pre-autenticación Kerberos
Las cuentas de Active Directory listadas anteriormente han sido configuradas para no requerir pre-autenticación Kerberos. La pre-autenticación ocurre cuando un usuario solicita un TGT (Ticket Granting Ticket) al KDC (Key Distribution Center) en el controlador de dominio. El usuario cifra una marca de tiempo, para prevenir ataques de repetición, con una clave derivada de su contraseña y envía la marca de tiempo cifrada al KDC. El KDC descifra la marca de tiempo cifrada confirmando que el usuario es quien dice ser, y luego devuelve un TGT cifrado al usuario junto con una clave de sesión.

Cuando un usuario está configurado para no requerir pre-autenticación, el paso descrito anteriormente no se realiza, permitiendo a cualquier usuario solicitar un TGT en nombre del usuario mal configurado. El KDC no tiene forma de validar la identidad del solicitante y, por lo tanto, seguirá emitiendo un TGT cifrado. El mensaje del KDC que contiene el TGT cifrado y la clave de sesión se denomina AS-REP.
Un atacante puede explotar esta vulnerabilidad solicitando TGTs para los usuarios mal configurados, intentando descifrarlos de forma offline y recuperando la contraseña del usuario, como se muestra en la siguiente prueba de concepto:

{==POC==}
PS> Get-ADUser -filter {DoesNotRequirePreAuth -eq $true} | Select Name
```
{==PASTE_OUTPUT==}
```
#### Impacto: Medio
{==OPTION IF vulnerable account with high priv like DA and weak PWD, impact High==} Un atacante que explote este problema obtendría acceso rápidamente a cuentas con altos privilegios, lo que llevaría al compromiso total del dominio {==XREF_DOMAIN==}.
{==OPTION IF vulnerable account with high priv like DA and NO weak PWD, impact High==} Un atacante que explote este problema obtendría rápidamente acceso a los hashes de contraseñas de cuentas con altos privilegios. Aunque estas cuentas no se observaron usando contraseñas débiles, un atacante podría ser capaz de descifrar los hashes con más tiempo y recursos, lo que podría llevar al compromiso total del dominio {==XREF_DOMAIN==}.
{==OPTION IF vulnerable account(s) with no priv like DA and weak pwd, impact Medium==} Un atacante que explote este problema podría comprometer rápidamente cuentas {==de servicio==} del dominio. Las cuentas {==de servicio==} del dominio comprometidas podrían utilizarse para acceder a recursos o sistemas adicionales, o para intentar ataques de escalada de privilegios dentro del dominio {==XREF_DOMAIN==}.
{==OPTION IF vulnerable account(s) with no priv like DA and NO weak pwd, impact Medium==} Un atacante que explote este problema obtendría rápidamente acceso a los hashes de contraseñas de cuentas {==de servicio==} del dominio. Aunque estas cuentas no se observaron usando contraseñas débiles, un atacante podría ser capaz de descifrar los hashes con más tiempo y recursos, lo que luego podría ser utilizado para escalar privilegios dentro del dominio {==XREF_DOMAIN==}.
#### Probabilidad: Alto
{==OPTION IF weak password, likelihood High==} Existen numerosas herramientas públicas disponibles para explotar este problema. Cualquier usuario de dominio con bajos privilegios podría recuperar los hashes de contraseñas de las cuentas de dominio configuradas para no requerir pre-autenticación. Además, se observó que un gran número de cuentas tienen contraseñas débiles (véase la sección {==XREF_WEAK_DOMAIN_USER_PASSWORDS==}).
{==OPTION IF not weak password, likelihood Medium==} Existen numerosas herramientas públicas disponibles para explotar este problema. Cualquier usuario de dominio con bajos privilegios podría recuperar los hashes de contraseñas de las cuentas de dominio asociadas con un SPN. Sin embargo, las cuentas {==de servicio==} del dominio mencionadas anteriormente necesitarían tener contraseñas débiles, lo cual no se observó que fuera el caso.
#### Recomendación
Se recomienda revisar las cuentas afectadas y asegurarse de que ninguna cuenta esté configurada sin pre-autenticación Kerberos. Si esto no es posible por razones de compatibilidad, asegurarse de que las cuentas afectadas utilicen contraseñas robustas para reducir el riesgo de un compromiso exitoso.
