---
category: "CNF"
cvss: "TBA"
---
### Proxy ARP Habilitado
La función Proxy ARP estaba habilitada en el dispositivo{s||} indicado anteriormente. Esto permite que los routers respondan a solicitudes ARP destinadas a otra máquina y luego enruten los paquetes hacia el destino correspondiente.
#### Impacto: Medio
Un dispositivo de red que actúe como proxy para solicitudes ARP extenderá el acceso de capa dos a través de múltiples segmentos de red conectados a sus interfaces, pudiendo comprometer la seguridad perimetral.
#### Probabilidad: Bajo
Existen herramientas de ARP como Bettercap, disponibles en internet, que pueden utilizarse para explotar este hallazgo.
#### Recomendación
Se recomienda deshabilitar Proxy ARP en las interfaces del router mediante el siguiente comando:

```
no ip proxy-arp
```
