---
category: "{==APP-DAT/NET==}"
cvss: "TBC"
---
### SNMP Disponible Externamente
Los sistemas afectados {permiten||permite} conexiones externas utilizando el Protocolo Simple de Administración de Red (SNMP) a través del puerto UDP {==161==}.

Por defecto, SNMP es un protocolo en texto claro y también es vulnerable a ataques de fuerza bruta o de diccionario contra la cadena de comunidad. {==OPTION SNMPv3==} Cabe señalar que en este caso parece estar en uso SNMP v3, que ofrece cifrado y mecanismos de autenticación seguros.
#### Impacto: Medio
{==OPTION SNMPv1,2==} Un atacante podría obtener información potencialmente sensible relacionada con los dispositivos de red si intercepta el tráfico SNMP o identifica exitosamente una cadena de comunidad válida. {==OPTION SNMPv3==} Un atacante que explote una mala configuración o vulnerabilidad en el servicio SNMP podría obtener información sensible relacionada con los dispositivos de red.
#### Probabilidad: Bajo
Un atacante necesitaría interceptar la comunicación SNMP o identificar exitosamente una cadena de comunidad débil. {==OPTION SNMPv3==} Actualmente no se conocen vulnerabilidades para SNMP v3; sin embargo, un atacante podría intentar adivinar o realizar fuerza bruta a las credenciales para autenticarse exitosamente en el servicio.
#### Recomendación
Si SNMP no es necesario externamente, debe deshabilitarse o filtrarse para permitir únicamente el acceso desde direcciones IP de confianza. {==OPTION SNMPv1,2==} Se recomienda utilizar SNMPv3, que admite autenticación mediante nombre de usuario y contraseña, y comunicación cifrada. {==OPTION SNMPv3:==}Asegurarse de que SNMP esté configurado para utilizar los mecanismos de seguridad para autenticación y privacidad. Consulte la siguiente URL para obtener más información:

[https://www.snmp.com/snmpv3/snmpv3_intro.shtml]()
