---
category: "MAL"
cvss: "3.1"
---
### Mala Configuración de Antivirus Endpoint Solution
La solución antivirus instalada en los endpoints puede ser desactivada fácilmente por un usuario sin privilegios especiales, lo que permite que los sistemas queden sin protección activa. Esta debilidad expone los equipos a malware, ejecución de código no autorizado y otras amenazas, ya que el antivirus deja de monitorear y bloquear actividad maliciosa cuando es deshabilitado.

Durante la evaluación se confirmó que la protección podía ser desactivada sin restricciones desde el propio endpoint.
#### Impacto: Bajo
Un atacante o personal interno podría deshabilitar el antivirus y ejecutar archivos maliciosos de manera local, o infectarse de forma inadvertida sin que la solución de seguridad lo detecte.
#### Probabilidad: Medio
Dado que la desactivación del antivirus puede realizarse directamente desde el endpoint y no requiere privilegios especiales ni explotación de vulnerabilidades técnicas, existe una posibilidad real de que un usuario interno o un atacante con acceso local desactive la protección, incrementando el riesgo de infección o ejecución de archivos maliciosos.
#### Recomendación
Se debe establecer la solución antivirus de forma centralizada para evitar que un usuario pueda deshabilitar la función de protección, mediante la solicitud de una contraseña de administrador para la modificación de su configuración. Adicionalmente, se recomienda gestionar la configuración de los endpoints a través de políticas de grupo (GPO) o consola centralizada para garantizar que la protección permanezca activa en todo momento.
