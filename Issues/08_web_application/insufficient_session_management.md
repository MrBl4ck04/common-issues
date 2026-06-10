---
category: "APP-ATH"
cvss: "TBC"
---
### Gestión de Sesiones Insuficiente
El sitio web afectado{s||} {are|is} vulnerable a vulnerabilidades relacionadas con sesiones. Como resultado, un atacante podría potencialmente obtener acceso a sesiones activas, lo que llevaría al compromiso de cuentas de usuario. La{==s==} siguiente{==s==} configuración{==es==} deja{==n==} al sitio web{s||} vulnerable a ataques relacionados con sesiones:

{==URL:==}
* {==Login Uses Existing Session==}
* {==Logout Does Not Clear Server Session==}
* {==Session ID in Website URLs==}
* {==Website Supports Concurrent Sessions==}
* {==No Session Termination Functionality==}

{== NOTE: Bold and underline the configuration heading in the following to make it into subsections for each configuration ==}

{==Login Uses Existing Session==}
**El Inicio de Sesión Utiliza la Sesión Existente**
Dado que el sitio web no crea un nuevo identificador de sesión al iniciar sesión el usuario, el sitio web es vulnerable a la fijación de sesión. Si un atacante puede obtener o preestablecer la cookie de sesión en el navegador de la víctima antes de que esta inicie sesión, el atacante puede usarla para obtener una sesión autenticada.

{==Logout Does Not Clear Server Session==}
**El Cierre de Sesión No Elimina la Sesión del Servidor**
La funcionalidad de cierre de sesión del sitio web no elimina la sesión del usuario en el servidor. {== When a user clicks the "Logout" link, they are redirected to the "logon.aspx" page, and their session cookie is removed.==} Sin embargo, la sesión no finaliza en el servidor, lo que significa que si la cookie de sesión es recreada, la sesión del usuario sigue activa.

{==Session ID in Website URLs==}
**ID de Sesión en las URL{==s==} del Sitio Web**
El sitio web{s||} include{||s} el ID de sesión {==in some URLs, as shown below:==}
{==http://url?sessionid=FIXME==}
{==SCREENSHOT==}

{==Website Supports Concurrent Sessions==}
**El Sitio Web Admite Sesiones Concurrentes**
El sitio web{s||} permite{||n} múltiples inicios de sesión simultáneos con las mismas credenciales válidas, cada uno con una sesión independiente.

{==No Session Termination Functionality==}
**Sin Funcionalidad de Terminación de Sesiones**
El sitio web no muestra una lista de sesiones activas en la página {=="Mi Perfil"==} o páginas similares. No se proporciona a los usuarios la posibilidad de terminar sesiones activas. Esto significa que las víctimas cuyas cuentas hayan sido comprometidas no tendrán la capacidad de forzar el cierre de sesión de los atacantes.
#### Impacto: Medio
{==Login Uses Existing Session==} Si un atacante puede secuestrar la sesión de un usuario, el atacante iniciará sesión como dicho usuario y podrá acceder a información confidencial o personal.

{==Logout Does Not Clear Server Session==} Un atacante que obtenga acceso a un ID de sesión seguirá pudiendo continuar la sesión del usuario, incluso después de que el usuario original haya cerrado sesión en el sitio web.

{==Session ID in Website URLs==} Un atacante local podría visualizar estas||esta URL{s||}, por ejemplo, si {they are||it is} guardada{==s==} en el historial del navegador. Esto le daría acceso a información confidencial dependiendo del rol de la víctima.

{==Website Supports Concurrent Sessions==} La responsabilidad es escasa si las credenciales son compartidas, ya que las acciones auditadas no pueden vincularse a una persona específica. Al no existir alertas ni prevención de sesiones concurrentes, los usuarios podrían no saber si su cuenta ha sido comprometida.

{==No Session Termination Functionality==} Los atacantes permanecerían autenticados en la cuenta comprometida incluso si la víctima es consciente de ello y ha cambiado la contraseña de la cuenta.

{==GenericOrMultiple==} Un atacante podría aprovechar estas vulnerabilidades para comprometer cuentas de usuario válidas. Esto afectaría la confidencialidad de los datos almacenados en el sitio web en caso de que se comprometa una cuenta con privilegios.
#### Probabilidad: Bajo
{==Login Uses Existing Session==} Generalmente, un atacante necesitará tener acceso al equipo que utiliza la víctima para establecer la cookie y luego copiarla, antes de que la víctima use el sitio web.

{==Logout Does Not Clear Server Session==} Un atacante tendría que obtener acceso a un ID de sesión válido, ya sea mediante un ataque de intermediario (man-in-the-middle) o explotando otra vulnerabilidad en el sitio web.

{==Session ID in Website URLs==} Un atacante necesitará acceso local al equipo de la víctima, acceso a un servidor o a un servidor proxy que haya registrado las URL{s||}, o podría interceptar el tráfico cuando atraviesa una red compartida.

{==Website Supports Concurrent Sessions==} Se requerirían credenciales válidas para generar una sesión válida.

{==No Session Termination Functionality==} Un atacante primero necesitaría comprometer una cuenta de usuario válida.

{==GenericOrMultiple==} Un atacante tendría que obtener acceso a una sesión válida explotando otras vulnerabilidades del sitio web u obtener las credenciales de las cuentas de las víctimas. {==IfPhysicalOrSameNetworkAccessRequried==} Adicionalmente, un atacante necesitaría acceso físico al equipo de la víctima o realizar ataques de intermediario para explotar estas configuraciones.
#### Recomendación
{==Login Uses Existing Session==} Se recomienda crear una nueva sesión cuando el usuario inicia sesión. Esto puede hacerse abandonando la sesión anónima y creando una nueva. El siguiente artículo ofrece más información:
{==PHP==} https://php.net/manual/en/function.session-regenerate-id.php
{==ASPNet==} https://docs.microsoft.com/en-gb/dotnet/api/system.web.sessionstate.httpsessionstate.abandon

{==Logout Does Not Clear Server Session==} Se recomienda garantizar que la sesión del lado del servidor finalice cuando el usuario cierre sesión.

{==Session ID in Website URLs==} No se deben incluir IDs de sesión en las URLs; deben almacenarse únicamente en una cookie marcada con los atributos "Secure" y "HttpOnly".

{==Website Supports Concurrent Sessions==} Se recomienda implementar controles del lado del servidor para prevenir sesiones concurrentes. Existen diversos mecanismos disponibles. {==OPTION==} Para ASP.NET, considere el uso de la propiedad "System.Web.Security.MembershipUser.IsOnline". Puede encontrar más información en la siguiente URL:
https://docs.microsoft.com/en-gb/dotnet/api/system.web.security.membershipuser.isonline
{==Others==} Se recomienda implementar controles del lado del servidor para prevenir sesiones concurrentes. Se debe crear un contador asignado a una sesión específica cada vez que un usuario inicia sesión. Este debe almacenarse en el servidor, por ejemplo en bases de datos, y no en el lado del cliente. Al iniciar sesión, los scripts del lado del servidor deben verificar si el usuario ya ha iniciado sesión previamente mediante el contador e invalidar cualquier sesión creada anteriormente.

{==No Session Termination Functionality==} Se recomienda proporcionar una lista de sesiones activas en la página "Mi Perfil" o páginas similares para cada usuario. Esto debe permitir a los usuarios terminar sesiones activas. Alternativamente, proporcionar a los usuarios la capacidad de terminar sesiones activas tras un cambio de contraseña exitoso.

Para más información sobre la gestión de sesiones, consulte el siguiente artículo de OWASP:

[https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html]()
