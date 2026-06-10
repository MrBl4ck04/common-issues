---
category: "CNF"
cvss: "N/A"
---
### Endurecimiento SSH Insuficiente
Una revisión de los archivos de configuración de SSH en el servidor{s||} afectado indicó que {no han sido||no ha sido} endurecido conforme a las mejores prácticas de la industria.

El servicio{s no están|| no está} configurado para requerir autenticación de 2 factores (véase la sección {==XREFSingleFactorAuth==}). Además, no se observaron varias otras mejores prácticas de seguridad, tales como:

 * Bloqueo de inicios de sesión con la cuenta root.
 * Bloqueo del reenvío de puertos SSH.
 * Bloqueo del reenvío X11.
 * Registro de acciones realizadas a través de SFTP.
 * Registro de huellas dactilares de claves SSH cuando los usuarios se autentican.
 * Deshabilitación de algoritmos de cifrado débiles (véase la sección {==XREFWeakSSHEncryption==})
#### Impacto: Medio
La falta de endurecimiento podría facilitar que un atacante apunte a otros sistemas y podría dificultar la respuesta a incidentes y su detección.
#### Probabilidad: Bajo
Un atacante necesitaría estar autenticado para explotar la mayoría de estos problemas.
#### Recomendación
Se recomienda endurecer la configuración del servidor SSH conforme a las mejores prácticas de la industria, tal como se describe en la guía de Mozilla a continuación:

[https://infosec.mozilla.org/guidelines/openssh.html#configuration]()
