---
category: "ATH"
cvss: "N/A"
---
### Sin Autenticación Centralizada
El firewall{s were not|| was not} configurado para utilizar autenticación centralizada, como TACACS+ o RADIUS. En cambio, el firewall{s have|| has} varias cuentas de usuario locales configuradas que se utilizan para autenticar. {==OPTION==} Tenga en cuenta que algunas de estas cuentas de usuario locales parecen ser compartidas (véase la sección {==XREFSharedUserAccounts==}).
#### Impacto: Medio
La falta de autenticación centralizada aumenta la carga administrativa de gestión de los firewalls, ya que las contraseñas deben cambiarse en múltiples lugares en lugar de en un único sistema central. {==OPTION==} Esto podría ser un factor que contribuye al uso actual de cuentas compartidas (véase la sección {==XREFSharedUserAccounts==}).
#### Probabilidad: Medio
Se observó que todos los firewall{s were|| was} utilizan cuentas locales. Se desconoce si existen otros sistemas automatizados para ayudar a gestionar las cuentas de usuario.
#### Recomendación
Se recomienda considerar el uso de un sistema de autenticación centralizado, como TACACS+ o RADIUS.
