---
category: "CNF"
cvss: "4.3"
---
### Sin Verificación de Correo Efectiva en Dominios No Utilizados
Aunque el dominio {==DOMAIN==} {no es utilizado por|| no es utilizado por} {==CLIENTNAME==} para el correo electrónico, al no existir verificación de correo en {estos dominios||este dominio}, es posible utilizar el dominio{s||} como origen de phishing para intentar engañar al personal de {==CLIENTNAME==}. {==OPTION==} Nótese que también existen otros dominios de {==CLIENTNAME==}, tales como {==DOMAINS==}.
{==OPTION==} Nótese que existe un registro SPF en el dominio principal {==DOMAIN==}, y que este está configurado para utilizar firma DKIM.

La práctica recomendada actualmente consiste en configurar registros SPF, firma DKIM y DMARC, no solo para el dominio principal, sino también para todos los subdominios y cualquier otro dominio de la organización.

El Sender Policy Framework (SPF) es un sistema de validación de correo electrónico basado en registros DNS que permite a los servidores de correo receptores verificar que el correo entrante provenga de un host autorizado por los administradores de ese dominio.

DomainKeys Identified Mail (DKIM) es una tecnología utilizada por el servidor de correo emisor para firmar criptográficamente el mensaje con una clave privada. El servidor de correo receptor puede entonces utilizar la clave pública publicada para verificar que el remitente es legítimo y que el mensaje no ha sido alterado.

Domain-based Message Authentication, Reporting & Conformance (DMARC) se apoya en SPF y DKIM para definir cómo los destinatarios deben gestionar los mensajes que fallan la verificación, y para permitir que se envíen informes al dominio legítimo cuando alguien intenta suplantar mensajes de ese dominio.
#### Impacto: Medio
Un atacante podría suplantar correos electrónicos de los dominios afectados y utilizarlos para atacar a {==los empleados o clientes==} de {==CLIENTNAME==} mediante ingeniería social. La reputación de la organización también podría verse dañada si un atacante envía correos maliciosos o inapropiados que aparenten ser de {==CLIENTNAME==}.
#### Probabilidad: Medio
Es relativamente sencillo enviar un correo electrónico suplantado, y existen varias herramientas públicas que permiten automatizar este proceso. {==OPTION==} Aunque todo el correo de {==CLIENTNAME==} se envía a través de {==DOMAIN==}.com, durante la prueba varios miembros del personal creyeron que los correos provenientes de {==SPOOFED_DOMAIN==} eran legítimos.
#### Recomendación
Se recomienda configurar tecnologías de autenticación de correo en todos los dominios de la organización, no solo en el dominio principal utilizado para el correo legítimo.
Para un dominio aparcado sin uso, el siguiente registro SPF indicaría que ningún host está autorizado a enviar correo desde dicho dominio:

```
{==DOMAIN==} TXT "v=spf1 -all"
```

El siguiente registro wildcard indicaría que todas las claves del dominio sin uso han expirado:

```
*._domainkey.{==DOMAIN==} TXT "v=DKIM1; p="
```

El siguiente es un ejemplo de registro DMARC para un dominio que no tiene intención de enviar correo, con la política de rechazar cualquier correo proveniente de dicho dominio:

```
_dmarc.{==DOMAIN==} TXT "v=DMARC1; p=reject;
rua=mailto: dmarc-abuse-reports@{==REPORT_DOMAIN==}; ruf=mailto:dmarc-failure-reports@{==REPORT_DOMAIN==}"
```

Nótese que modificar el registro DMARC de cada dominio sin uso puede ser una tarea laboriosa; por ello, se puede utilizar un CNAME dentro de cada dominio aparcado para reducir el esfuerzo:

```
_dmarc.{==PARKED_DOMAIN==} CNAME _dmarc.parked.{==PARKED_DOMAIN==}.
```

En el dominio central, el registro tendría el siguiente aspecto:

```
_dmarc.parked.{==PARKED_DOMAIN==} TXT "rua=mailto: dmarc-abuse-reports@{==REPORT_DOMAIN==}.com; ruf=mailto:dmarc-failure-reports@{==REPORT_DOMAIN==}.com"

*._report._dmarc.{==DOMAIN==} TXT "v=DMARC1"
```

Para más información, consulte las siguientes directrices del NCSC:

[https://www.ncsc.gov.uk/collection/email-security-and-anti-spoofing]()
