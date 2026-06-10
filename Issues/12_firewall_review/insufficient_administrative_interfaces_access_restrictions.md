---
category: "TBA"
cvss: "TBA"
---
### Restricciones de Acceso Insuficientes en las Interfaces Administrativas
Los dispositivos de firewall {==s==} a continuación tienen sus interfaces{==s==} de gestión administrativa, disponibles a través de HTTPS y SSH, accesibles desde un gran número de rangos de red internos{==OPTION Amend if they are also exposed externally==}. Esto podría permitir a un atacante en la red interna apuntar hacia las interfaces{==s==} administrativas del firewall:

{==List services, internal IP ranges and interfaces per device==}
#### Impacto: Medio
Un atacante que logre obtener credenciales válidas, por ejemplo mediante ingeniería social o un ataque de fuerza bruta, podría tomar el control administrativo de {==these devices|this device==}.
#### Probabilidad: Bajo
El servicio{==s==} sería identificado rápidamente; sin embargo, un atacante necesitaría estar en la red interna y contar con credenciales válidas para poder continuar.
#### Recomendación
Se recomienda aplicar controles de acceso más estrictos para permitir únicamente a direcciones IP o rangos de IP autorizados el acceso a {==this service|these services==}. Además, asegúrese de que todo el acceso administrativo esté protegido con una contraseña compleja que cumpla con la política de seguridad de la organización.
