---
category: "PWD"
cvss: "7"
---
### Contraseña No Requerida para el Comando Sudo
La configuración de sudo en {==HOSTNAME==} contiene entradas excesivamente permisivas que permiten a usuarios específicos ejecutar cualquier comando del sistema como root sin proporcionar su contraseña. A continuación se muestra un ejemplo:

/etc/sudoers.d/USER
```
USER ALL=(ALL) NOPASSWD: /usr/bin/COMMAND
```
#### Impacto: Alto
Un atacante que comprometa una cuenta podría escalar sus privilegios fácilmente y tomar el control total del servidor. Esto podría resultar en el acceso a recursos sensibles en {==HOSTNAME==}.
#### Probabilidad: Bajo
El atacante necesitaría haber obtenido acceso previo a {==HOSTNAME==}.
#### Recomendación
Se recomienda asegurarse de que los usuarios deban ingresar su contraseña al ejecutar comandos mediante sudo. Además, considerar aplicar permisos granulares a comandos específicos, en lugar de permitir "ALL=(ALL)". Asegurarse de que no se permitan binarios con técnicas conocidas de escalada de privilegios, como "/bin/su", "/usr/bin/vim" o "/usr/sbin/tcpdump". Consultar la siguiente página para obtener la lista completa:

[https://gtfobins.github.io]()

Por último, asegurarse de realizar auditorías periódicas de la membresía en grupos de seguridad y de los derechos de acceso de los usuarios para evitar que se otorguen permisos inapropiados a las cuentas. Consultar las siguientes directrices del NCSC para obtener más información:

[https://www.ncsc.gov.uk/guidance/10-steps-managing-user-privileges]()
