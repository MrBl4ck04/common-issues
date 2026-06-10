---
category: "LOG"
cvss: "N/A"
---
### Política de Retención de Registros Insuficiente
{==OPTION==} La discusión con el personal relevante reveló una política poco clara para la retención de registros de los controladores de red de área local inalámbrica. Como resultado, los registros relevantes que podrían ser utilizados en investigaciones forenses o planes de respuesta a incidentes podrían no estar disponibles cuando se requieran.

{==OPTION==} La discusión con el personal relevante reveló que los registros de los controladores de red de área local inalámbrica se retienen por solo {==NUMBER==} días. Como resultado, los registros relevantes que podrían ser utilizados en investigaciones forenses o planes de respuesta a incidentes podrían no estar disponibles cuando se requieran.
#### Impacto: Medio
Aunque los controladores envían registros a un servidor remoto mediante syslogd, los registros relevantes que podrían ser utilizados en investigaciones forenses o planes de respuesta a incidentes podrían no estar disponibles.
#### Probabilidad: Bajo
Se observó que los registros se envían a un servidor remoto. Para que esto se convierta en un problema, un atacante necesitaría obtener acceso a la red inalámbrica y realizar ataques adicionales desde allí.
#### Recomendación
Se recomienda establecer una política rigurosa para la retención de registros en el servidor remoto e implementar controles para garantizar que dicha política se cumpla.

{==OPTION==} Se recomienda considerar un período mínimo de retención de 90 días de registros.
