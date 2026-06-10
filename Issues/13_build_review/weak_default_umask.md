---
category: "PRV"
cvss: "3.3"
---
### Umask Predeterminado Débil
El sistema{s Linux||} listado anteriormente utiliza el umask predeterminado de 022, lo que significa que todos los archivos creados por los usuarios serán legibles por cualquier usuario del sistema de forma predeterminada.

Esto se ilustra en el siguiente ejemplo, donde un archivo recién creado tiene el permiso de lectura establecido para todos los usuarios del sistema:

```
{==EXAMPLE==}
```
#### Impacto: Medio
Un atacante con acceso local al sistema podría leer cualquier archivo creado por otros usuarios, siempre que tenga permiso para acceder a la carpeta que los contiene. Esto podría resultar en la exposición de información sensible o credenciales (véase la sección {==XREFFilesystemPermissions==}) a otros usuarios del sistema.
#### Probabilidad: Bajo
Un atacante necesitaría tener acceso local al sistema para explotar esta vulnerabilidad.
#### Recomendación
Se recomienda establecer un umask más restrictivo para que los archivos creados por los usuarios solo sean accesibles por el propio usuario y su grupo de forma predeterminada. Esto puede realizarse estableciendo la siguiente opción "UMASK" en /etc/login.defs:

```
UMASK           027
```
