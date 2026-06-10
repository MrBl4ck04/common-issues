---
category: "{==APP-CNF/NET==}"
cvss: "N/A"
---
### SSH Disponible Externamente
El servicio Secure Shell (SSH) está disponible externamente en los sistemas afectados{||} listados anteriormente.
#### Impacto: Medio
Un atacante que adivine o realice fuerza bruta a credenciales válidas podría autenticarse en el sistema{||s} y así tomar el control administrativo completo. Esto podría resultar en que el atacante acceda a datos sensibles almacenados en el sistema{||s} y {los||lo} utilice como plataforma de lanzamiento para ataques adicionales.
#### Probabilidad: Bajo
Un atacante necesitaría adivinar, realizar fuerza bruta u obtener de alguna otra manera credenciales válidas para autenticarse. {==OPTION==} Se desconoce si se ha implementado autenticación de dos factores mediante claves SSH.
#### Recomendación
Se recomienda restringir el acceso a {estos servicios||este servicio} ya sea mediante la inclusión en lista blanca de direcciones IP específicas que necesiten conectarse a {ellos||él}, o requiriendo que los usuarios se conecten a una VPN antes de poder acceder al{||os} servicio{||s} SSH.

Alternativamente, considerar requerir que los usuarios se autentiquen tanto con claves SSH como con contraseñas, configurando ambos valores en la opción de configuración "AuthenticationMethods" de OpenSSH, como se muestra a continuación:

```
AuthenticationMethods "publickey,password" "publickey,keyboard-interactive"
```

Consulte las páginas del manual de OpenSSH para obtener más información:

[https://www.openssh.com/manual.html]()

Si lo anterior no es factible, considerar implementar protecciones contra fuerza bruta utilizando un programa como fail2ban, si no está ya implementado. Consulte la siguiente URL para obtener más detalles:

{==OPTION UBUNTU==} [https://help.ubuntu.com/community/Fail2ban]()

{==OPTION CENTOS==} [https://www.digitalocean.com/community/tutorials/how-to-protect-ssh-with-fail2ban-on-centos-7]()

Como mínimo, asegurarse de que las cuentas capaces de utilizar el servicio{||s} estén protegidas con una contraseña compleja, que se adhiera a las políticas de contraseñas de la organización, y que el software del servicio se mantenga actualizado con los últimos parches de seguridad.
