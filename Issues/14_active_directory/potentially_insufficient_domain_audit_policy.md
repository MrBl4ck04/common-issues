---
category: TBA
cvss: TBA
---
### Política de Auditoría de Dominio Potencialmente Insuficiente
La política de auditoría para los controladores de dominio de Active Directory en el {==dominio/bosque==} "{==FQDN==}" es potencialmente insuficiente. La configuración actual de la política de auditoría no cumple con las recomendaciones de referencia actuales de Microsoft; las políticas no conformes se listan a continuación:

* {==Los eventos de inicio de sesión solo se registran cuando ocurre un fallo, pero no cuando el inicio de sesión es exitoso.==}
* {==Los eventos de gestión de cuentas de equipo solo se registran cuando son exitosos, pero no cuando ocurre un fallo.==}
#### Impacto: Medio
Puede existir un impacto en la rendición de cuentas de las acciones realizadas en los sistemas del dominio si no es posible verificar cuándo los usuarios se autentican en los sistemas, o cuándo fallan las operaciones de gestión de cuentas. Esto podría llevar a la falta de información útil sobre actividades maliciosas, como ataques de fuerza bruta de usuarios del dominio, en caso de que se requiera una investigación ante un incidente (véase la sección {==XREF_LogsRotationPolicy==}).
#### Probabilidad: Bajo
Aunque los eventos descritos probablemente ocurran de forma regular, las situaciones en las que los registros necesarios son requeridos, como el compromiso de un sistema, tienen menor probabilidad de ocurrir.
#### Recomendación
Se recomienda revisar la política de auditoría actual y considerar realizar cambios basados en las mejores prácticas del sector. El siguiente artículo detalla las recomendaciones de referencia de Microsoft para la configuración de auditoría y destaca dónde se recomienda registro adicional además de los valores predeterminados de Windows.

[https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/plan/security-best-practices/audit-policy-recommendations]()
