---
category: "{==APP-CNF/CNF==}"
cvss: "5.3"
---
### SNMP Expone Información del Sistema
El sistema{s||} afectado{s||} {tiene||tienen} el servicio del Protocolo Simple de Administración de Red (SNMP) disponible con la cadena de comunidad {==predeterminada "public"==}. Esto expone una gran cantidad de información del sistema, incluyendo detalles sobre las interfaces de red instaladas, información de enrutamiento del dispositivo y varios otros parámetros del sistema.
#### Impacto: Bajo
Se expone información del sistema útil para un atacante, como la topología de red. Esto podría resultar en la facilitación de ataques adicionales contra la infraestructura.
#### Probabilidad: Medio
Existen muchas herramientas SNMP disponibles gratuitamente que pueden mostrar esta información.
#### Recomendación
Se recomienda deshabilitar o filtrar SNMP si no está en uso. Si SNMP es utilizado, implemente SNMPv3 con contraseñas robustas y únicas (véase la sección {==XREFSNMPv2InUse==}).
