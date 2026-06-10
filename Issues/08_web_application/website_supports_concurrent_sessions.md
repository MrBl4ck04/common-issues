---
category: "APP-ATH"
cvss: "N/A"
---
### El Sitio Web Admite Sesiones Concurrentes
El sitio web afectado{s||} permite múltiples inicios de sesión simultáneos utilizando las mismas credenciales válidas, otorgando a cada uno una sesión independiente.
#### Impacto: Medio
La responsabilidad es escasa si las credenciales son compartidas, ya que las acciones auditadas no pueden vincularse a una persona específica. Al no existir alertas ni prevención de sesiones concurrentes, los usuarios podrían no saber si su cuenta ha sido comprometida.
#### Probabilidad: Bajo
Un atacante necesitaría conocer o adivinar credenciales válidas para iniciar sesión en el sitio web{s||}.
#### Recomendación
Se recomienda implementar controles del lado del servidor para prevenir sesiones concurrentes. Para más información, consulte la siguiente URL:

[https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html#simultaneous-session-logons]()

{==OPTION==} Para ASP.NET, considere el uso de la propiedad "System.Web.Security.MembershipUser.IsOnline". Puede encontrar más información en la siguiente URL:

[https://learn.microsoft.com/en-gb/dotnet/api/system.web.security.membershipuser.isonline]()

{==OPTION==} Si prevenir las sesiones concurrentes no es factible por requisitos del negocio, considere implementar monitoreo de sesiones para detectar patrones inusuales, como múltiples inicios de sesión concurrentes desde diferentes ubicaciones o dispositivos. Se recomienda configurar alertas en caso de que se detecten patrones inusuales y notificar tanto al usuario como al equipo de seguridad.
