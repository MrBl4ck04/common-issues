---
category: "CNF"
cvss: "5.3"
---
### Servicio DNS Permite Snooping de Caché
El servicio del Sistema de Nombres de Dominio (DNS) en el{||los} sistema{s||} externo{s||} listados anteriormente responde a consultas de dominios de terceros que no tienen activado el bit de recursión.

Para más información, consulte el siguiente enlace:

[https://resources.infosecinstitute.com/topics/hacking/dns-cache-snooping/]()
#### Impacto: Bajo
Si este servicio DNS es utilizado por la red de la organización, un atacante podría identificar qué servicios en línea está utilizando la organización.
#### Probabilidad: Medio
Esta información puede obtenerse utilizando cualquier herramienta de consulta DNS. El servicio DNS debe estar en uso para procesar solicitudes DNS de usuarios internos.
#### Recomendación
Se recomienda no permitir el acceso externo al servicio DNS si no es estrictamente necesario, y configurarlo para rechazar consultas no recursivas.
