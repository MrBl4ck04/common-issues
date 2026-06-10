---
category: "ATH"
cvss: "N/A"
comment: |
  This issue should only be reported on build reviews where the configuration file has been reviewed. It is not possible to accurately verify the number of factors required from attempting to authenticate to the service alone, as it is possible to configure a password prompt before other methods.
---
### Autenticación SSH de Factor Único Permitida
Todos los sistemas del entorno requieren únicamente un factor (ya sea una contraseña o una clave SSH) para autenticarse en ellos.
#### Impacto: Medio
Un atacante que obtenga la contraseña o la clave SSH de un usuario podría autenticarse en los sistemas y potencialmente obtener control administrativo completo si hubiese comprometido la contraseña del usuario. Esto podría resultar en el acceso no autorizado a los sistemas y a los datos que contienen. {==OPTION==} Tenga en cuenta que se observó que varios usuarios tenían contraseñas débiles, como se analiza en la sección {==XREFWeakLinuxPasswords==}.
#### Probabilidad: Bajo
Un atacante necesitaría obtener una contraseña o una clave SSH para explotar este problema.
#### Recomendación
Se recomienda configurar los servidores para requerir autenticación multifactor. {==OPTION==} Esto puede realizarse estableciendo la siguiente directiva en el archivo de configuración de OpenSSH para exigir el uso tanto de una clave SSH como de una contraseña:

```
RequiredAuthentications2 publickey,password
```

{==OPTION==} Existen varios mecanismos que pueden utilizarse para lograr esto en Windows, como el uso de tarjetas inteligentes, tal como se detalla en la siguiente documentación de Microsoft.

[https://docs.microsoft.com/en-gb/windows/security/identity-protection/smart-cards/smart-card-architecture]()
