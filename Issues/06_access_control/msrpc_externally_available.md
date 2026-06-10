---
category: "{==APP-CNF/NET==}"
cvss: "5.3"
---
### MSRPC Disponible Externamente
Se encontró que el servicio Microsoft Remote Procedure Call (MSRPC) está escuchando en los siguientes puertos TCP de los sistemas afectados listados anteriormente.

Un atacante puede utilizar el mapeador de puertos MSRPC para enumerar los servicios que escuchan en el host. A continuación se muestra un ejemplo de la información que puede obtenerse del mapeador de puertos MSRPC:

```
$ dcedump {==IPADDRES==}
{==OUTPUT==}
```
#### Impacto: Bajo
Se expone innecesariamente información del sistema que podría ser útil para un atacante. Esto también indica que el host no ha sido suficientemente protegido y filtrado por firewall.
#### Probabilidad: Medio
Se puede acceder al servicio MSRPC de forma anónima y existen varias herramientas disponibles en línea que pueden utilizarse para enumerar los servicios en ejecución.
#### Recomendación
A menos que sea estrictamente necesario el acceso externo al servicio MSRPC, se recomienda deshabilitar el acceso a estos puertos en el firewall. Si se requiere acceso externo, debe restringirse únicamente a direcciones IP de confianza.
