---
category: "PRV"
cvss: "5.7"
---
### Configuración de BIOS de Estación de Trabajo Sin Protección
La estación de trabajo proporcionada no tenía configurada una contraseña de BIOS. Esto permitiría a alguien que obtuviera acceso al sistema modificar configuraciones de bajo nivel, como el orden de arranque de los dispositivos.

{==OPTION==} Además, la estación de trabajo permitía al usuario seleccionar un dispositivo de arranque alternativo al inicio mediante el menú de arranque inicial.
#### Impacto: Medio
Un atacante podría modificar la configuración a nivel de BIOS y arrancar la estación de trabajo desde medios alternativos, lo que potencialmente le permitiría eludir las restricciones de seguridad locales. Esto podría resultar en el acceso no autorizado a información sensible almacenada en el dispositivo.
#### Probabilidad: Bajo
Un atacante necesitaría obtener acceso físico desapercibido a una estación de trabajo. Esto es más probable que lo realice alguien que tenga acceso autorizado al sistema interno.
#### Recomendación
Se recomienda asegurarse de que todas las estaciones de trabajo tengan configurada una contraseña de BIOS segura y que solo puedan arrancar desde el disco duro principal.
