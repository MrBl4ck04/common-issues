---
category: "ATH"
cvss: "N/A"
---
### Sin Autenticación Centralizada en Linux
No se identificó ningún sistema de autenticación centralizada en uso en los servidores Linux revisados. {==OPTION==} Las mismas cuentas existían en todos los servidores, y la inspección de los hashes de contraseñas indicó que las contraseñas eran idénticas en los diferentes sistemas para cada cuenta. Sin embargo, estas cuentas fueron creadas localmente en cada servidor, en lugar de formar parte de un sistema de autenticación centralizado como LDAP.
#### Impacto: Medio
Un atacante podría aprovechar la falta de gestión centralizada para dificultar el mantenimiento de cuentas de usuario en toda la red. Esto podría resultar en que las contraseñas permanezcan sin cambios durante períodos prolongados y en que cuentas de usuario obsoletas queden activas en los sistemas en producción.
#### Probabilidad: Medio
El número relativamente pequeño de sistemas y cuentas reduce la probabilidad de que queden cuentas obsoletas en los sistemas. {==OPTION==} Parece existir un proceso automatizado para gestionar cuentas de usuario en múltiples sistemas; sin embargo, se desconoce la efectividad de dicho proceso. {==OPTION==} La naturaleza de los sistemas sugiere que la rotación de personal probablemente sea baja.
#### Recomendación
Se recomienda considerar el uso de un sistema de autenticación centralizado, como Kerberos con LDAP, para gestionar las cuentas de usuario en todo el entorno. Si esto no es posible, asegurarse de que los usuarios establezcan contraseñas fuertes y únicas, y que se implementen procesos para eliminar las cuentas de usuario en todo el entorno cuando el personal cause baja.
