---
category: "{==APP-CNF/CNF==}"
cvss: "5.3"
---
### Dominio Registrado a Nombre de una Persona
El dominio{s a continuación están|| DOMAIN está} registrado{s||} a nombre de una persona individual, en lugar de a una dirección organizacional.

{==DOMAINS==}

La información del registrante está disponible en las bases de datos públicas de WHOIS, como se muestra en el ejemplo a continuación:

$ whois {==DOMAIN==}
```
{==FIXME==}
```
#### Impacto: Bajo
Se divulga información innecesaria que podría utilizarse en ataques de ingeniería social. Además, si esta persona abandona la organización, retendrá el control del dominio y recibirá cualquier notificación relacionada con él, como avisos de vencimiento.
#### Probabilidad: Medio
La información de dominio es de acceso público y generalmente es recopilada por atacantes que desean conocer más sobre posibles víctimas.
#### Recomendación
Se recomienda actualizar la información de registro del dominio a una dirección y cargo genérico dentro de la organización, en lugar de a una persona individual.
