---
category: "APP-ATH"
cvss: "3.7"
---
### Tiempo de Expiración Insuficiente del Token de Restablecimiento de Contraseña
Cuando un usuario solicita el restablecimiento de su contraseña, se genera un token para autorizar la solicitud. {==OPTION EXPIRY TIME:==}Sin embargo, el token es válido durante {==24==} horas, lo cual puede ser excesivo ya que incrementa el riesgo de compromiso. {==OPTION NEVER EXPIRE:==}Sin embargo, el token no tiene fecha de expiración y es válido hasta que se use, lo que aumenta el riesgo de compromiso.

{==SCREENSHOT_OF_RECEIVED_EMAIL==}
#### Impacto: Medio
Un atacante que obtenga acceso a un token de restablecimiento de contraseña, por ejemplo mediante acceso físico o remoto al equipo del usuario, visualización de registros del servidor web o copias de seguridad de cuentas de correo electrónico, podría cambiar la contraseña del usuario {==OPTION EXPIRY TIME:==}en caso de que actúe dentro del período de validez de {==24==} horas del token.{==OPTION NEVER EXPIRE:=}en caso de que el token no haya sido utilizado todavía.
#### Probabilidad: Bajo
Un atacante necesitaría obtener acceso físico o lógico al equipo o a la copia de seguridad del correo electrónico de la víctima.
#### Recomendación
Se recomienda invalidar el token de restablecimiento de contraseña tras un período apropiado, por ejemplo diez minutos. Esto debe realizarse mediante funcionalidades del lado del servidor, sin depender de cookies o scripts del lado del cliente. Consulte las siguientes URL{==s==} para obtener más información:

[https://cheatsheetseries.owasp.org/cheatsheets/Forgot_Password_Cheat_Sheet.html#url-tokens]()
{==OPTION .NET==}[https://learn.microsoft.com/en-us/aspnet/identity/overview/features-api/account-confirmation-and-password-recovery-with-aspnet-identity]()
