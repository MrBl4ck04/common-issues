---
category: "{==APP-ATH/PRC==}"
cvss: "N/A"
---
### Proceso Débil de Restablecimiento de Contraseñas
Durante la prueba de penetración, se escucharon varias llamadas de soporte en las que un usuario solicitaba el restablecimiento de su contraseña. Aunque las llamadas se realizaban principalmente a través del sistema telefónico interno, no parecía existir ningún proceso para verificar la identidad del usuario. {==OPTION==} Dado el tamaño de la organización, es poco probable que el miembro del equipo de TI reconozca a los usuarios por teléfono.

{==OPTION==} Adicionalmente, la contraseña proporcionada a estos usuarios no fue generada aleatoriamente y resultó ser muy débil ("P******1"). No se sabe si las cuentas de usuario estaban configuradas para requerir un cambio de contraseña al iniciar sesión; sin embargo, se observó que las siguientes tres cuentas de usuario tenían esta contraseña predeterminada:

{==LIST_OF_ACCOUNTS==}
#### Impacto: Medio
Un atacante externo podría obtener credenciales válidas en la red llamando al soporte de TI y solicitando una contraseña olvidada. Adicionalmente, los usuarios internos podrían apoderarse de las cuentas de otros usuarios. Esto podría resultar en acceso no autorizado a sistemas y datos sensibles de la organización. {==OPTION==} Dado que la contraseña predeterminada proporcionada a los usuarios era muy débil, podría ser adivinada o atacada por fuerza bruta, permitiendo potencialmente a un atacante comprometer las cuentas de otros usuarios.
#### Probabilidad: Medio
Los ataques de ingeniería social son cada vez más frecuentes, y {==las múltiples ubicaciones físicas de CLIENTNAME aumentan la probabilidad de un ataque exitoso por teléfono.==}
#### Recomendación
Se recomienda revisar los procedimientos para usuarios remotos que soliciten contraseñas olvidadas, y asegurarse de que su identidad sea verificada adecuadamente antes de restablecer su contraseña. {==OPTION==} Cuando se restablezca una contraseña, debe establecerse como una contraseña robusta y única que el usuario deba cambiar en el primer inicio de sesión.
