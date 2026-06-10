---
category: "APP-CNF"
cvss: "5.3"
---
### Enumeración de Usuarios mediante Apache UserDir
Un atacante puede determinar si los nombres de usuario del sistema operativo son válidos verificando si su directorio personal existe mediante solicitudes específicas al servidor web Apache. El siguiente enlace muestra que el usuario "root" existe, ya que se muestra un error de permisos.

{==http://website/~root==}
```
You don't have permission to access /~root on this server.
```

Cuando se utiliza un nombre de usuario inválido, se devuelve un mensaje de error diferente:
{==http://website/~invaliduser==}
```
{==ERROR==}
```
#### Impacto: Bajo
Un atacante puede usar esto para identificar cuentas de usuario válidas en el sistema. Estos nombres de usuario podrían luego utilizarse en un ataque de adivinación de contraseñas o de ingeniería social.
#### Probabilidad: Medio
Esta es una vulnerabilidad común y existen varias herramientas automatizadas disponibles públicamente para explotarla. Sin embargo, un atacante necesitaría adivinar contraseñas válidas o explotar otra vulnerabilidad para aprovecharse de este problema.
#### Recomendación
Considerar deshabilitar la directiva "UserDir" habilitada por defecto en el archivo "httpd.conf" de Apache de la siguiente manera:

```
UserDir Disabled
```
