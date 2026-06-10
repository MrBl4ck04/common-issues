---
category: "{==APP-CNF/NET==}"
cvss: "5.3"
---
### Solicitudes de Timestamp ICMP Permitidas
Se recibió una respuesta a una solicitud de timestamp del Protocolo de Mensajes de Control de Internet (ICMP) en el sistema{s||} afectado{s||} listado{s||} anteriormente. Una solicitud de timestamp ICMP permite descubrir la hora y fecha configuradas en el dispositivo.

{==HOSTS==}

A continuación se muestra un ejemplo de prueba de concepto:

```
$ sudo /usr/sbin/hping3 --icmp --icmp-ts HOST
len=46 ip={==HOST==} ttl=48 id=47194 icmp_seq=1 rtt=15.2 ms
ICMP timestamp: Originate=45124593 Receive=45138003 Transmit=45138003
ICMP timestamp RTT tsrtt=16
```
#### Impacto: Bajo
Se expone información innecesaria del sistema relacionada con la hora y fecha configuradas en el host. Esta información puede ser útil al intentar evadir protocolos de autenticación basados en tiempo.
#### Probabilidad: Medio
El envío de solicitudes de timestamp ICMP revela fácilmente la hora y fecha configuradas en el host remoto.
#### Recomendación
Se recomienda considerar el filtrado de todas las solicitudes de timestamp ICMP externas en el firewall o router externo para este host. Si la organización requiere específicamente que las solicitudes de timestamp ICMP estén disponibles de forma externa, se sugiere permitir el acceso a esta función únicamente desde fuentes conocidas y de confianza.
