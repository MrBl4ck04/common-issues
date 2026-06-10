---
category: "CNF"
cvss: "2.1"
---
### Comandos Magic SysRq Habilitados
Linux proporciona una serie de atajos de teclado para realizar acciones de bajo nivel en el sistema operativo, a los que se puede acceder presionando las teclas Ctrl, Alt y SysRq (o en el caso de un portátil, Impr Pant) en combinación con una letra específica. Estas pueden utilizarse para realizar acciones como remontar el sistema de archivos como solo lectura, terminar procesos o provocar un reinicio o bloqueo inmediato del sistema.

Una lista completa de funcionalidades puede encontrarse en el siguiente artículo, {==OPTION==} aunque algunos de estos comandos están deshabilitados en Debian por defecto.

[https://www.kernel.org/doc/html/v4.15/admin-guide/sysrq.html#what-are-the-command-keys]()
#### Impacto: Medio
Un atacante puede realizar acciones no deseadas en el sistema, como terminar el servidor gráfico X11. {==OPTION==} Sin embargo, no parecía ser posible utilizar estos comandos para obtener acceso adicional al sistema.
#### Probabilidad: Bajo
Aunque las teclas magic SysRq son bien conocidas, no existe una ruta obvia para explotarlas de forma significativa.
#### Recomendación
Se recomienda asegurar que las teclas magic SysRq estén deshabilitadas con las siguientes opciones de sysctl:

```
kernel.sysrq = 0
```
