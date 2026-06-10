---
category: "{==APP-CNF/NET==}"
cvss: "TBC"
---
### Servicios UNIX Heredados Disponibles
El sistema{s||} afectado{s||} {ejecutan||ejecuta} los siguientes servicios de red heredados:

{==HOSTS and SERVICES==}

Estos servicios de red heredados fueron diseñados originalmente para pruebas de conexiones de red y medición de tiempos de ida y vuelta, y no son necesarios en casi ninguna circunstancia. Echo ha sido reemplazado por solicitudes de eco ICMP.

Un atacante puede aprovechar el diseño de algunos de estos protocolos, como echo y CHARGEN, para causar una denegación de servicio contra hosts que ejecutan el mismo servicio, suplantando la dirección IP de un host y enviando datos a otro. Esto resulta en un bucle infinito de mensajes que podría consumir los recursos del host y de la red.
#### Impacto: Medio
Un atacante podría explotar estos servicios como parte de un ataque de denegación de servicio dirigido a otros sistemas en la red.
#### Probabilidad: Bajo
Es poco probable que un atacante elija apuntar a estos servicios, y existen ataques de denegación de servicio mucho más efectivos que pueden realizarse con acceso a la red local.
#### Recomendación
Se recomienda deshabilitar los servicios heredados o filtrar el tráfico hacia estos puertos.
