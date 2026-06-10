---
category: "PWD"
cvss: "8.1"
---
### Reutilización de Contraseña de Cuenta de Administrador Local
La contraseña de la cuenta de administrador local {==Administrator==} es reutilizada entre múltiples sistemas dentro del dominio de Active Directory {==DOMAIN==}. Esto significa que un atacante que obtenga acceso administrativo a uno de estos sistemas podría comprometer cualquier otro sistema con la misma contraseña de cuenta de Administrador local mediante la técnica pass-the-hash.

Aunque Microsoft publicó una actualización en mayo de 2014 para prevenir los ataques pass-the-hash, este parche aún permitía el hash de la cuenta de Administrador local predeterminada (RID 500), como se describe en el siguiente artículo:

[https://posts.specterops.io/pass-the-hash-is-dead-long-live-localaccounttokenfilterpolicy-506c25a7c167]()

{==OPTION==} Nótese que fue posible obtener esta contraseña mediante {==METHOD==} como se discute en la sección {==XREFLocaAdminPassword==}.
#### Impacto: Alto
Un atacante que comprometa uno de estos sistemas podría moverse lateralmente por la red y comprometer otros sistemas, lo que le permitiría tomar el control total de la red. Esto podría resultar en el compromiso completo del entorno de Active Directory.
#### Probabilidad: Medio
Las cuentas de administrador local son un objetivo habitual para los atacantes, y existen diversas herramientas y técnicas disponibles para explotarlas. Sin embargo, para hacerlo, un atacante necesitaría obtener derechos administrativos locales en uno de estos sistemas.
#### Recomendación
Se recomienda deshabilitar la cuenta de Administrador local si no es necesaria. Alternativamente, considere implementar la Solución de Contraseña de Administrador Local de Windows (Windows LAPS), que cambia automáticamente la contraseña del Administrador a una contraseña única y robusta en cada sistema, cambia la contraseña cada dos semanas y almacena las contraseñas en Active Directory. Consulte el siguiente artículo para más información:

[https://learn.microsoft.com/en-us/windows-server/identity/laps/laps-overview]()
