---
category: "CNF"
cvss: "N/A"
---
### Posible Fortalecimiento Insuficiente del Sistema de Archivos
Las carpetas {==/tmp/ and /home/==} en el servidor{s listed below|| "NAME"} forman parte del sistema de archivos principal y no han sido montadas con restricciones para evitar que los usuarios creen o ejecuten archivos SUID o binarios.
#### Impacto: Medio
Un atacante con bajos privilegios que obtenga acceso al sistema{s||}, por ejemplo al comprometer un servicio en ejecución, podría crear y ejecutar archivos en la carpeta /tmp/ o dentro de sus carpetas de inicio. Esto podría permitirle ejecutar código arbitrario en el sistema, incluyendo herramientas de ataque o exploits del kernel en un intento de escalar sus privilegios.
#### Probabilidad: Bajo
Un atacante necesitaría obtener acceso al sistema{s||} explotando otra vulnerabilidad, por ejemplo comprometiendo un servicio en ejecución o utilizando credenciales débiles o robadas.
#### Recomendación
Se recomienda considerar mover {==/tmp/ and /home/==} a particiones separadas y montarlas con las opciones "noexec", "nodev" y "nosuid" para evitar que un atacante pueda ejecutar código, crear dispositivos o crear binarios con setUID dentro de esas carpetas. Restringir los permisos del sistema de archivos para impedir que los usuarios normales escriban en cualquier otra carpeta.
