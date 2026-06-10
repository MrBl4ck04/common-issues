---
category: "ATH"
cvss: "6.8"
---
### Cargador de Arranque Linux Sin Protección
El cargador de arranque Grub en el {==laptop==} no implementa protección por contraseña, lo que permite a un usuario modificar las opciones de arranque del sistema operativo. Esto permitiría a un atacante arrancar el sistema en modo de usuario único presionando "e" en el menú principal de Grub y luego añadiendo la siguiente línea a las opciones del kernel:

```
init=/bin/bash
```

El sistema entonces arrancaría en modo de usuario único, proporcionando al atacante un shell con privilegios de root. A partir de este punto, tendría control administrativo completo del sistema y podría eliminar cualquier opción de fortalecimiento de seguridad o configuración de Linux.
#### Impacto: Alto
Un atacante podría obtener control administrativo completo del dispositivo, lo que le permitiría eludir la mayoría de las restricciones de seguridad implementadas. Esto podría resultar en el acceso irrestricto a todos los datos y configuraciones del sistema.
#### Probabilidad: Medio
El modo de usuario único es una técnica ampliamente conocida para obtener acceso administrativo a un sistema Linux. Sin embargo, un atacante requeriría acceso físico al sistema para explotar esta vulnerabilidad.
#### Recomendación
Se recomienda asegurarse de que el cargador de arranque Grub esté configurado de forma segura en todos los sistemas, con una contraseña fuerte y única, para evitar que los usuarios puedan modificar las opciones de arranque. Además, considerar ocultar el menú de Grub estableciendo el tiempo de espera en cero y eliminando cualquier otra opción del menú que no sea necesaria. Tenga en cuenta que las actualizaciones del kernel suelen añadir nuevas entradas al menú de Grub, por lo que estas deberán eliminarse tras producir una imagen actualizada.
