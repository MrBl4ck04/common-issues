---
category: "ATH"
cvss: "TBA"
---
### La Estación de Trabajo Permite Arranque Alternativo
Fue posible arrancar la estación de trabajo de muestra ({==HOSTNAME==}) desde medios alternativos, como un dispositivo USB extraíble o CD-ROM. Esto podría permitir a un atacante con acceso físico a la estación de trabajo, pero sin credenciales administrativas, acceder a información sensible como los hashes de contraseñas de cuentas locales, que podrían utilizarse para planificar ataques adicionales contra los recursos de {==CLIENTNAME==}.
#### Impacto: Medio
Un atacante podría intentar iniciar un sistema operativo alternativo con el fin de eludir restricciones o acceder a datos sensibles, como los hashes de contraseñas almacenados. Esto podría resultar en el compromiso de cuentas locales y el acceso no autorizado al sistema.
#### Probabilidad: Medio
La distribución física y los patrones de trabajo de {==CLIENTNAME==} hacen probable que esto pase desapercibido, especialmente si se lleva a cabo al inicio o al final de una jornada laboral normal.
#### Recomendación
Se recomienda restringir el arranque del sistema a una única partición del disco duro local. Esto debería estar respaldado por una contraseña de BIOS compleja para evitar cambios no autorizados. Un nivel adicional de seguridad podría lograrse implementando cifrado completo del disco. Tenga en cuenta que, en algunos casos, las contraseñas y restricciones del BIOS pueden ser eliminadas con acceso físico al hardware.
