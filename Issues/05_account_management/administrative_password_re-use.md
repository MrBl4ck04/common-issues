---
category: "PWD"
cvss: "TBC"
---
### Reutilización de Contraseñas Administrativas
Se observó que variaciones de la misma contraseña fueron utilizadas en varios lugares.

Estos incluían los siguientes:

 * {==Una cuenta de dominio que era miembro del grupo de seguridad de dominio privilegiado "Administrators"==}
 * {==La cuenta local "Administrator" en varios de los sistemas evaluados==}
 * {==Un inicio de sesión de SQL Server==}
 * {==Dispositivos de infraestructura de red==}

{==OPTION==} Las conversaciones con el personal de TI indicaron que variantes de esta contraseña habían sido utilizadas durante varios años en {==CLIENTNAME==}.

{==Por favor, tenga en cuenta que en muchos casos estas contraseñas resultaron ser relativamente débiles, como se discute en los problemas XREF, XREF y XREF.==}

{==OPTION==} Nótese que la contraseña de la cuenta de Administrador local también es compartida entre múltiples sistemas, como se discute en la sección {==XREFLocalAdministratorPasswordReuse==}.
#### Impacto: Alto
Un atacante que adivine u obtenga la contraseña de cualquiera de estos lugares podría potencialmente comprometer otras cuentas de usuario o recursos de {==CLIENTNAME==}. Esto podría resultar en el compromiso total del entorno.
#### Probabilidad: Medio
Probar una contraseña obtenida en múltiples sistemas o cuentas de usuario es una estrategia de ataque habitual. {==OPTION==} Además, dado que la contraseña ha estado en uso durante mucho tiempo, es probable que sea conocida por personas que ya no trabajan en {==CLIENTNAME==}.
#### Recomendación
Se recomienda evitar el uso de la misma contraseña para múltiples cuentas de usuario y sistemas, especialmente si alguna de estas cuentas tiene acceso privilegiado a sistemas o recursos.
