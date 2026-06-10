---
category: "CNF"
cvss: "4.7"
---
### Registro SPF Ausente en el Dominio
El dominio{s indicado a continuación no tiene|| "DOMAIN" no tiene} configurado{s||} un registro DNS de Sender Policy Framework (SPF){s||}.

{==DOMAINLIST==}

SPF es un sistema de validación de correo electrónico diseñado para detectar la suplantación de remitentes. Permite a los servidores de correo receptores verificar que el correo entrante de un dominio provenga de un host autorizado por los administradores de ese dominio. La ausencia de un registro SPF permite a los atacantes suplantar correos electrónicos del dominio.
#### Impacto: Alto
Un atacante podría suplantar correos electrónicos del dominio{s||} afectado{s||} y utilizarlos para atacar a los empleados de la organización mediante ingeniería social. La reputación de la organización también podría verse dañada si un atacante envía correos maliciosos o inapropiados que aparenten ser de {==CLIENTNAME==}.
#### Probabilidad: Alto
Es relativamente sencillo enviar un correo electrónico suplantado, y existen varias herramientas públicas que permiten automatizar este proceso.
#### Recomendación
Se recomienda configurar {||un} registro{s||} SPF con política de fallo estricto para evitar que los atacantes suplanten correos electrónicos del dominio{s||} afectado{s||}. Cabe señalar que el servidor de correo receptor debe estar configurado para respetar los registros SPF a fin de proporcionar protección contra correos suplantados. Para más información sobre SPF, consulte el siguiente enlace:

[https://en.wikipedia.org/wiki/Sender_Policy_Framework]()
