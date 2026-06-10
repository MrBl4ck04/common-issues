---
category: "PRV"
cvss: "N/A"
---
### Cuenta de Administrador Local Predeterminada Habilitada
La cuenta de Administrador local predeterminada (RID 500) fue encontrada habilitada en el sistema{s||} afectado{s||} listado{s||} anteriormente.

{==OPTION==} Adicionalmente, se observó que esta cuenta tenía la misma contraseña en varios sistemas (véase el problema {==XREFLocalAdministatorPasswordReuse==}), incluyendo la estación de trabajo de prueba proporcionada.
#### Impacto: Alto
Cualquier persona que obtenga la contraseña del Administrador local, o su hash, puede comprometer completamente el sistema. Dado que la cuenta de Administrador local no puede bloquearse, es más susceptible a ataques de fuerza bruta. Esto podría resultar en que un atacante que obtenga el hash de esta cuenta pueda realizar un ataque pass-the-hash y autenticarse en otros servidores.
#### Probabilidad: Bajo
Aunque la cuenta de Administrador local predeterminada (RID 500) es habitualmente explotada por usuarios malintencionados, un atacante necesitaría obtener el hash de la contraseña del Administrador local para realizar ataques adicionales. {==OPTION==} Nótese que, dado que el sistema{s no está||s no están} cifrado{s||}, esto sería trivial con acceso físico sin restricciones.
#### Recomendación
Se recomienda deshabilitar la cuenta de Administrador local si no es necesaria. Alternativamente, considere implementar la Solución de Contraseña de Administrador Local de Windows (Windows LAPS), que cambia automáticamente la contraseña del Administrador a una contraseña única y robusta en cada sistema, cambia la contraseña cada dos semanas y almacena las contraseñas en Active Directory. Consulte el siguiente artículo para más información:

[https://learn.microsoft.com/en-us/windows-server/identity/laps/laps-overview]()
