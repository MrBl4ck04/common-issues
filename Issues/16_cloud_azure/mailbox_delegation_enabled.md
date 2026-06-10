---
category: "CNF"
cvss: "N/A"
---
### Delegación de Buzón Habilitada
La delegación de buzón permite a los usuarios gestionar el correo y el calendario de otros usuarios en su nombre. Actualmente, existen {==xx out of yy==} cuentas activas con permisos de delegación de buzón habilitados, como se muestra en el siguiente ejemplo:

{==SCREENSHOT==}
#### Impacto: Medio
Un atacante que abuse de este problema podría acceder a datos potencialmente sensibles pertenecientes a otros usuarios.
#### Probabilidad: Bajo
Un usuario malicioso primero necesitaría comprometer una cuenta que haya sido configurada con acceso a otros buzones.
#### Recomendación
Se recomienda considerar deshabilitar esta funcionalidad a menos que sea estrictamente necesaria. En el centro de administración de Exchange (EAC), deshabilitar la delegación de buzón para un usuario navegando a Destinatarios -> Buzones. Hacer clic en el buzón del que se desea eliminar la delegación y luego en Editar. En la página de propiedades del buzón, hacer clic en Delegación de buzón; para eliminar un permiso de un delegado, seleccionar el delegado en la lista bajo el permiso correspondiente y hacer clic en Eliminar. Alternativamente, considerar utilizar el cmdlet de PowerShell "Remove-MailboxPermission" para eliminar permisos del buzón de un usuario.

Para más información, consulte la siguiente URL:

[https://learn.microsoft.com/en-us/powershell/module/exchange/remove-mailboxpermission?view=exchange-ps]()
