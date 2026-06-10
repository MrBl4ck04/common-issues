---
category: "{==APP-CNF/CNF==}"
cvss: "5.8"
---
### Registro MX Único
El registro{s||} DNS para el{los dominios a continuación||dominio DOMAIN} solo contiene un único registro de intercambio de correo (MX) - {||MXRECORD (MXIP)}. Si esta dirección IP se volviera inaccesible por algún motivo, es muy probable que el tráfico de correo electrónico para este dominio sea devuelto al remitente.

{==DOMAINS==}
#### Impacto: Medio
La mayoría de los servidores de correo tienen un período de reintento de varias horas. Sin embargo, si ocurriera una interrupción prolongada del servidor de correo o de la conexión a Internet en la que se encuentra, el correo podría ser devuelto al remitente. Esto podría resultar en pérdida de información y daño a la reputación de la organización.
#### Probabilidad: Bajo
Las conexiones a Internet son generalmente confiables, y tanto la conexión a Internet como la infraestructura del servidor de correo pueden contar con mecanismos de resiliencia incorporados. Además, muchos servidores de correo intentarán reenviar el correo periódicamente si el servidor no responde.
#### Recomendación
Se recomienda agregar un registro MX secundario para reducir el riesgo sobre la disponibilidad del correo electrónico. La mayoría de los proveedores de servicios de Internet ofrecen servicios de retransmisión de correo de respaldo.
