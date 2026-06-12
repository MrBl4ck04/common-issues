---
category: "BUILD-UAC"
cvss: "7.8"
---
### Control de Cuentas de Usuario (UAC) Deshabilitado o Mal Configurado
Se identificaron sistemas en los que el Control de Cuentas de Usuario (UAC) de Windows se encuentra deshabilitado o configurado en su nivel más bajo, sin requerir confirmación del usuario para operaciones que requieren privilegios elevados. UAC es un mecanismo de seguridad fundamental que limita el impacto de malware y código malicioso al requerir aprobación explícita para acciones que requieren privilegios de administrador.

Sistemas afectados:
{==LISTOFSYSTEMS==}

{==PROOF OF CONCEPT - e.g., registry value HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System\EnableLUA = 0==}
#### Impacto: Alto
Con UAC deshabilitado, cualquier proceso que se ejecute en el contexto de un usuario con cuenta de administrador local tendrá privilegios completos de administrador de forma automática, sin requerir confirmación. Un atacante que logre ejecutar código en el sistema (por ejemplo, mediante phishing o explotación de otra vulnerabilidad) obtendría automáticamente privilegios de administrador local, facilitando la instalación de malware persistente, el volcado de credenciales y el movimiento lateral.
#### Probabilidad: Medio
La explotación requiere que el atacante haya comprometido previamente el sistema mediante otra vulnerabilidad o vector de ataque. Sin embargo, la ausencia de UAC elimina una barrera de seguridad significativa que dificultaría la escalación de privilegios y la persistencia del atacante.
#### Recomendación
Se recomienda habilitar UAC en todos los sistemas Windows y configurarlo al nivel "Notificar siempre" o al menos "Notificar cuando las aplicaciones intentan realizar cambios" (configuración predeterminada). Aplicar la configuración mediante Directiva de Grupo para garantizar la consistencia en todos los sistemas del dominio. Los usuarios estándar no deben tener cuentas de administrador local para las tareas cotidianas.
