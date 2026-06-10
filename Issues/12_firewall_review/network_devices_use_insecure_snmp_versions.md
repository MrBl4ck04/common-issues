---
category: "TBA"
cvss: "TBA"
---
### Dispositivos de Red con Versiones Inseguras de SNMP
La inspección de la configuración de los dispositivos de red listados a continuación reveló que se utiliza SNMP para monitorear los dispositivos. {==OPTION SNMP v1 || SNMP v2c==} es un protocolo en texto claro y también es vulnerable a ataques de fuerza bruta o de diccionario contra la cadena de comunidad.

{==List devices using version 1 or 2c in table==}
#### Impacto: Medio
Un atacante podría obtener información potencialmente sensible relacionada con los dispositivos de red si intercepta el tráfico SNMP o identifica con éxito una cadena de comunidad válida.
#### Probabilidad: Bajo
Un atacante necesitaría obtener acceso a la red interna para interceptar las comunicaciones SNMP o identificar con éxito una cadena de comunidad débil en uso.
#### Recomendación
Se recomienda utilizar SNMPv3, que admite autenticación mediante nombre de usuario y contraseña, y comunicación cifrada. Consulte el siguiente artículo para más información:

{==OPTION Cisco==} https://www.dionach.com/blog/cisco-asa-firewall-hardening/#snmp
{==OPTION other==} Link to vendor SNMP documentation
