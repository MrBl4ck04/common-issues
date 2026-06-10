---
category: "PWD"
cvss: "TBC"
---
### Contraseñas Débiles en Inicios de Sesión de SQL Server
Se observó que las siguientes instancias de SQL Server tenían contraseñas débiles. {==En la mayoría de los casos, la contraseña era igual al nombre de usuario del inicio de sesión de SQL Server==}.

HOST
Username
Password
{==HOST==}
{==Username==}
{==P******d==}
#### Impacto: Medio
Cualquier persona en la red local que adivine estas contraseñas podría conectarse a las instancias de SQL Server y acceder a los datos alojados en ellas. En algunos casos, también podrían ejecutar comandos del sistema operativo. Esto podría resultar en la exfiltración de datos sensibles o en el compromiso de los servidores.
#### Probabilidad: Alto
Muchas de las contraseñas identificadas serían adivinadas rápidamente, especialmente por alguien con conocimiento de los sistemas o procedimientos internos.
#### Recomendación
Se recomienda deshabilitar la autenticación de SQL Server y utilizar la Autenticación Integrada de Windows, a menos que exista un requisito comercial específico para soportar la autenticación de SQL Server (véase la sección {==XREFSqlServerSupportsMixedMode==}). Si la autenticación de SQL Server es necesaria, asegúrese de que todos los inicios de sesión de SQL Server tengan contraseñas que cumplan con la política de seguridad de {==CLIENTNAME==}.
