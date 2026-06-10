---
category: "MAL"
cvss: "N/A"
---
### Protección contra Manipulación del Antivirus Sin Configurar
La inspección del {==XREF domain controller==} mostró que la función de protección con contraseña de acceso de {==Sophos'/ESET's==} {==(TAMPER_PROTECTION_FEATURE_NAME)==} no estaba habilitada. El propósito de esta protección es evitar que usuarios no autorizados deshabiliten la protección antivirus o modifiquen la configuración. Esto se muestra a continuación:

{==XREF_SCREENSHOT==}
#### Impacto: Medio
Un atacante podría modificar o deshabilitar la protección antivirus para intentar infectar los sistemas con virus, malware u otro software malicioso que de otro modo sería detectado. {==OPTION==} Esto también permitiría a un atacante eludir mecanismos de seguridad, como el Sistema de Prevención de Intrusiones Basado en Host (HIPs), para realizar actividades o ataques maliciosos adicionales.
#### Probabilidad: Bajo
Un atacante necesitaría primero obtener acceso administrativo a un sistema {==Windows==} afectado para acceder a la consola de gestión del antivirus local e intentar modificar o deshabilitar la protección antivirus.
#### Recomendación
Se recomienda habilitar {==TAMPER_PROTECTION_FEATURE_NAME==} en las instalaciones de antivirus para todos los sistemas de la red. Asegúrese de que la contraseña de protección contra manipulación elegida sea suficientemente compleja y cumpla con la política de contraseñas de la organización.
