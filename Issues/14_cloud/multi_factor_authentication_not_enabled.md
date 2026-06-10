---
category: "ATH"
cvss: "6.8"
---
### Autenticación Multifactor No Habilitada
La revisión del entorno {==CLOUDENVNAME==} de {==CLIENTNAME==} reveló que las cuentas de usuario no aplican la autenticación multifactor (MFA/2FA). {==OPTION==} Tenga en cuenta que los usuarios de {==CLIENTNAME==} se autentican en el portal mediante el Active Directory local, el cual requiere MFA.

{==[SCREENSHOT]==}
#### Impacto: Alto
Un atacante que obtenga la contraseña de un usuario, por ejemplo mediante ataques de adivinación de contraseñas o ingeniería social, obtendría acceso continuo al entorno {==CLOUDENVNAME==} como si fuera la víctima. En caso de que una cuenta de administrador sea comprometida, el atacante podría tomar el control total del entorno {==CLOUDENVNAME==}, lo que podría tener implicaciones reputacionales para {==CLIENTNAME==} y afectar la confidencialidad e integridad del entorno.
#### Probabilidad: Medio
Un atacante necesitaría adivinar una contraseña débil, explotar una contraseña reutilizada expuesta en otro lugar, comprometer el entorno donde se almacenan las contraseñas (como el equipo portátil de un administrador) o realizar un ataque de ingeniería social para robar credenciales válidas.
#### Recomendación
Se recomienda aplicar MFA para todas las cuentas de usuario. Si no es posible aplicarlo a todos los usuarios, debe exigirse como mínimo para las cuentas administrativas. Asegúrese de que MFA esté habilitado para los métodos de acceso que utilicen contraseñas o claves de acceso.

{==[OPTION AWS]==} Consulte el siguiente enlace para obtener más información sobre MFA en el entorno de AWS:

[https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_mfa_enable_virtual.html]()

{==[OPTION AZURE]==} El siguiente artículo proporciona más información sobre MFA en Azure:

[https://docs.microsoft.com/en-us/azure/multi-factor-authentication/multi-factor-authentication]()

Si MFA no es posible por razones de negocio, considere implementar otros controles como políticas de acceso condicional, por ejemplo, restringiendo el inicio de sesión de usuarios normales fuera de horarios predefinidos o desde rangos de red de origen no confiables.
