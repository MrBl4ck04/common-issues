---
category: "ATH"
cvss: "6.8"
---
### Autenticación Multifactor No Habilitada
Los siguientes portal{es||} no aplican la autenticación multifactor (MFA/2FA) para las cuentas de usuario {==OPTION==} como las cuentas de administrador.

{==XREFPORTALS==}

El siguiente ejemplo muestra cómo MFA no está configurado para la cuenta de usuario {==XREFUSERACCOUNT==}.
{==SCREENSHOT==}
#### Impacto: Alto
Un atacante que obtenga la contraseña de un usuario, por ejemplo mediante ataques de adivinación de contraseñas o ingeniería social, obtendría acceso continuo a {estos portales||este portal} como la víctima. En caso de que se comprometa una cuenta de administrador, esto podría permitir al atacante tomar el control total del entorno {==XREFPORTAL==}, lo que puede tener implicaciones reputacionales para {==CLIENTNAME==} y afectar la confidencialidad e integridad del entorno.
#### Probabilidad: Medio
Un atacante necesitaría adivinar una contraseña débil, explotar una contraseña reutilizada expuesta en otro lugar, comprometer el entorno donde se almacenan las contraseñas, como el portátil de un administrador, o realizar un ataque de ingeniería social para robar credenciales válidas.
#### Recomendación
Se recomienda aplicar MFA para todas las cuentas de usuario. Si no es posible aplicar MFA para todos los usuarios, al menos debería ser obligatorio para las cuentas administrativas. Asegurarse de que MFA esté habilitado para los métodos de acceso que utilicen contraseñas o claves de acceso.

Si MFA no es posible por razones de negocio, considerar otros controles como políticas de acceso condicional; por ejemplo, impedir el inicio de sesión de usuarios normales fuera de horarios predefinidos o desde rangos de red de origen de confianza específicos.
