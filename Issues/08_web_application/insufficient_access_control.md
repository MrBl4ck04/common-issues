---
category: "APP-ACC"
cvss: "TODO"
---
### Control de Acceso Insuficiente
La{s||} aplicación{es web afectadas no implementan||} web afectada no implementa un control de acceso adecuado para proteger la confidencialidad e integridad de los datos. Esto podría permitir a un atacante acceder a funcionalidades o datos a los que no está autorizado.

{==Detail the vulnerability and PoC, such as, anonymous access, access/modify other users data, performing restricted actions, privilege escalation==}
#### Impacto: Alto
{==Impact should be custom and specific to the vulnerability==}
#### Probabilidad: Alto
Las vulnerabilidades de control de acceso son fallos bien conocidos en aplicaciones web y son explotados con frecuencia por atacantes. {==Remainder of likelihood should be custom and specific to the vulnerability==}
#### Recomendación
Se recomienda revisar los mecanismos de control de acceso actuales y garantizar que los usuarios solo puedan acceder o modificar los recursos que les corresponden y únicamente realizar acciones autorizadas. Los controles de acceso deben aplicarse mediante código del lado del servidor, y no mediante código del lado del cliente.

El siguiente artículo del Open Web Application Security Project (OWASP) ofrece información adicional sobre las consideraciones al implementar un control de acceso seguro:

[https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html]()
