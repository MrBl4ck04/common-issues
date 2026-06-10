---
category: "CNF"
cvss: "N/A"
---
### Funciones de Seguridad Basadas en Virtualización del Portátil Sin Uso
Windows cuenta con varias funciones de seguridad basadas en virtualización, incluyendo Device Guard y Credential Guard, que ayudan a proteger los sistemas tanto contra ataques remotos como contra escalada de privilegios local. Estas funciones no están habilitadas en el equipo portátil de muestra.

Device Guard es un conjunto de funciones que trabajan juntas para evitar que código no confiable se ejecute dentro de Windows, estas son:

* Integridad de Código Configurable (CCI), que garantiza que solo se ejecute código confiable después del cargador de arranque.
* Integridad de Código Protegido por Modo Seguro Virtual (VSM), que mueve la Integridad de Código en Modo Kernel (KMCI) y la Integridad de Código del Hipervisor (HVCI) a VSM para protegerlos contra ataques.
* Arranque Seguro de Plataforma y UEFI, que se utiliza para garantizar que el cargador de arranque y el firmware UEFI no hayan sido alterados.

Credential Guard utiliza VSM para crear una versión aislada de la Autoridad de Seguridad Local (LSA/LSASS) para proteger el almacenamiento y la gestión de credenciales de usuario y del sistema.
#### Impacto: Medio
La falta de funciones de seguridad basadas en virtualización hace que el equipo portátil sea más susceptible a comprometerse mediante la ejecución de código no confiable y ataques de recolección de credenciales.
#### Probabilidad: Bajo
Un atacante necesitaría obtener credenciales válidas y acceso físico al equipo portátil para intentar realizar cualquiera de los ataques contra los que las funciones de seguridad basadas en virtualización están diseñadas para proteger.
#### Recomendación
Se recomienda implementar las funciones de seguridad basadas en virtualización en el equipo portátil. Puede encontrar más información sobre Device Guard y Credential Guard en la siguiente documentación de Microsoft:

[https://learn.microsoft.com/en-gb/windows/security/identity-protection/credential-guard/credential-guard-manage]()
[https://learn.microsoft.com/en-gb/windows/security/threat-protection/device-guard/introduction-to-device-guard-virtualization-based-security-and-windows-defender-application-control]()
