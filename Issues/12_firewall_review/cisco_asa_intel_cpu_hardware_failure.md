---
category: "UPD"
cvss: "4.2"
---
### Fallo de Hardware en CPU Intel del Cisco ASA
El firewall{s listed below|| HOSTNAME} Cisco ASA parece estar afectado por un problema de hardware relacionado con el SoC Intel C2000 en el que se basa el dispositivo. Este defecto puede causar un fallo completo del firewall tras varios años de operación.

El dispositivo{s||} debería ser elegible para reemplazo si cuenta con un contrato de soporte vigente. {==OPTION==} Tenga en cuenta que, al ser este dispositivo parte de un par de failover, el otro firewall del par también podría verse afectado.

Puede encontrarse más información en el siguiente artículo de soporte de Cisco:

[https://www.cisco.com/c/en/us/support/web/clock-signal.html#~faqs]()
#### Impacto: Alto
El dispositivo podría sufrir un fallo completo de hardware, dejando la red inoperativa.
#### Probabilidad: Medio
El firewall forma parte de un par de failover y, aunque este problema aumenta la probabilidad de un fallo, un gran número de dispositivos afectados sigue funcionando.
#### Recomendación
Se recomienda confirmar si el dispositivo es elegible para reemplazo y, de ser así, iniciar el proceso de solicitud de reemplazo con Cisco. De lo contrario, considere reemplazarlo por un modelo o dispositivo diferente que esté cubierto por un contrato de soporte y no se vea afectado por este problema.
