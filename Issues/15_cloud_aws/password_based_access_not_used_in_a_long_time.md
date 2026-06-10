---
category: "PRV"
cvss: "N/A"
---
### Acceso con Contraseña Sin Uso Prolongado
Los siguientes usuarios no han accedido a AWS en más de 90 días, lo que puede indicar que estas cuentas ya no son necesarias o que pertenecen a personal cuyos roles o cargos han cambiado. Esto puede indicar una deficiencia en la gestión de cuentas de usuario.

{==USER_LIST==}
#### Impacto: Medio
Las cuentas innecesarias podrían incrementar la probabilidad de compromiso mediante credenciales adivinadas, además de aumentar significativamente la sobrecarga administrativa de mantenimiento del servicio AWS IAM.
#### Probabilidad: Bajo
Un atacante necesitaría adivinar la contraseña de un usuario para explotar este problema. La víctima tendría que utilizar una contraseña débil, no tener MFA habilitado (véase la sección {==XREF_MFA_DISABLED==}), o bien cuentas de ex empleados podrían no haber sido eliminadas.
#### Recomendación
Se recomienda revisar estas cuentas para determinar si aún son necesarias. Si no lo son, elimínelas. Si lo son, verifique su propósito y aplique MFA (véase la sección {==XREF_MFA_DISABLED==}) si aún no está configurado. Asegúrese de que las cuentas de usuario sean revisadas periódicamente, por ejemplo cada tres meses, y de que los procesos de baja de empleados y cambios de rol incluyan la actualización de las cuentas de AWS. Revise los procedimientos de gestión de cuentas de usuario para asegurarse de que, si los usuarios ya no requieren acceso por API, sus claves sean revocadas o eliminadas (véase la sección {==XREF_API_ACCESS_KEY_NEVER_USED==}).
