---
category: "ATH"
cvss: "N/A"
---
### Los Servidores SQL Soportan Autenticación en Modo Mixto
Las instancias de SQL Server instaladas en el sistema{s||} afectado support{s||} la autenticación en modo mixto de SQL Server para conexiones desde otros hosts de la red.

El modo mixto permite la autenticación contra la base{s||} de datos utilizando cuentas de SQL Server, en lugar de la autenticación de Windows, que utiliza únicamente cuentas locales de Windows o de Active Directory.

{==OPTIONUnecryptedSQL==} Tenga en cuenta que, aunque las credenciales de inicio de sesión están cifradas con TLS, todo el tráfico restante se transmite sin cifrar, como se analiza en la sección {==XREFUnencryptedSQLTraffic==}.

{==OPTIONUnknown==} Tenga en cuenta que, por defecto, las credenciales de inicio de sesión generalmente están cifradas con TLS, aunque podrían enviarse sin cifrar a través de aplicaciones cliente heredadas o mal diseñadas. Además, toda la demás comunicación con SQL Server se realiza en texto claro a menos que se habiliten las comunicaciones cifradas.
#### Impacto: Medio
Las cuentas de SQL Server no están sujetas a las mismas políticas que las cuentas de Active Directory, por lo que es posible que no tengan configuradas políticas de contraseñas ni bloqueo de cuentas. Además, al no gestionarse de forma centralizada, suelen ser ignoradas, lo que puede derivar en contraseñas débiles que no se cambian durante largos períodos.
#### Probabilidad: Bajo
Un atacante necesitaría adivinar o aplicar fuerza bruta a una contraseña de SQL Server para explotar este problema. {==OPTION==} Tenga en cuenta que algunas cuentas fueron identificadas con contraseñas débiles, como se analiza en la sección {==XREFWeakSQLServerPasswords==}.
#### Recomendación
Dado que el servidor{s are|| is} parte del dominio interno y los clientes serán muy probablemente sistemas miembros del dominio, se recomienda deshabilitar la autenticación de SQL Server y utilizar la autenticación de Windows en su lugar. {==OPTION==} También se recomienda implementar comunicaciones cifradas para todas las instancias de SQL Server, mediante el uso de un certificado digital firmado por una Autoridad de Certificación de confianza. Esto podría ser interno e integrado en la infraestructura existente. Consulte el siguiente enlace para más información.

[https://learn.microsoft.com/en-us/sql/relational-databases/security/choose-an-authentication-mode]()
