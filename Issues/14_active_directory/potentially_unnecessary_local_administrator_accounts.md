---
category: "PRV"
cvss: "N/A"
---
### Cuentas de Administrador Local Potencialmente Innecesarias
Se observó que varios usuarios forman parte del grupo de administrador local en un gran número de estaciones de trabajo y servidores.

{==TABLE_OF_LOCAL_ADMINISTRATORS==}
#### Impacto: Alto
Un atacante que comprometa cualquiera de las cuentas que forman parte del grupo de administrador local podría escalar rápidamente sus privilegios y potencialmente comprometer todo el dominio {==DOMAIN==}.
#### Probabilidad: Bajo
Se observó que los usuarios forman parte del grupo administrativo local, lo que incrementa la probabilidad de que cualquiera de estas cuentas se vea comprometida a través de configuraciones incorrectas, como contraseñas débiles.
#### Recomendación
Se recomienda revisar el grupo de administrador local y verificar si los usuarios son necesarios. Esto debe complementarse con políticas y procedimientos para auditar regularmente estos grupos y asegurarse de que quienes pertenecen a ellos realmente requieren permisos administrativos.
