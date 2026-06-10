---
category: "CNF"
cvss: "N/A"
---
### Funciones de Seguridad Basadas en Virtualización Deshabilitadas
Windows {==10==} cuenta con una serie de nuevas funciones de seguridad basadas en virtualización, como Device Guard y Credentials Guard, que ayudan a proteger los sistemas tanto contra ataques remotos como contra la escalada de privilegios. Estas funciones no están habilitadas en el sistema{s||} analizado, como se muestra a continuación:

{==SCREENSHOT==}
#### Impacto: Medio
Un atacante que obtenga acceso al sistema{s||} podría aprovechar la ausencia de estas características de seguridad adicionales para comprometer el sistema con mayor facilidad. Esto podría resultar en una mayor vulnerabilidad ante ataques de escalada de privilegios o robo de credenciales.
#### Probabilidad: Bajo
Un atacante necesitaría obtener acceso al sistema{s||} y explotar otra vulnerabilidad para sacar provecho de este problema.
#### Recomendación
Se recomienda considerar implementar las funciones de seguridad basadas en virtualización en el sistema{s||}. Se puede encontrar más información sobre Device Guard y Credentials Guard en la siguiente documentación de Microsoft:

[https://docs.microsoft.com/en-gb/windows/security/identity-protection/credential-guard/credential-guard-manage]()
[https://docs.microsoft.com/en-gb/windows/security/threat-protection/device-guard/introduction-to-device-guard-virtualization-based-security-and-windows-defender-application-control]()
