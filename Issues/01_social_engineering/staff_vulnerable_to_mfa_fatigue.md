---
category: "PRC"
cvss: "7"
---
### Personal Vulnerable a la Fatiga de MFA
Se observó que miembros del personal aprobaron solicitudes de autenticación multifactor (MFA) provenientes de fuentes desconocidas o inesperadas. Esto podría permitir el acceso no autorizado a sistemas o información sensible.

{==OPTION==} Se generaron y enviaron solicitudes de MFA simuladas a {==NUMBER==} empleados que aparentaban provenir de fuentes legítimas, pero que estaban bajo el control de Dionach.
#### Impacto: Alto
Aprobar solicitudes de MFA de fuentes desconocidas puede resultar en acceso no autorizado a sistemas, comprometiendo la confidencialidad, disponibilidad e integridad de los datos almacenados o procesados. Esto podría derivar en una brecha de datos o en un compromiso mayor de la red.
#### Probabilidad: Medio
Dado que MFA es un control de seguridad crítico, los atacantes intentarán obtener aprobaciones de MFA del personal. Un atacante necesita credenciales válidas{==OPTION==}; sin embargo, esto fue logrado según se detalla en (ver sección {==XREFStaffVulnerableToCredentialHarvesting==}).
#### Recomendación
Se recomienda revisar y actualizar los procesos y políticas de aprobación de MFA para asegurarse de que se alineen con las mejores prácticas y mejoren la postura de seguridad general de la organización. Se sugiere realizar sesiones de formación periódicas para el personal sobre prácticas seguras de MFA, haciendo énfasis en la importancia de reportar solicitudes de MFA sospechosas que no hayan sido iniciadas por el propio usuario. Se recomienda también considerar la implementación de controles adicionales, como mecanismos de alerta ante solicitudes de MFA sospechosas.
