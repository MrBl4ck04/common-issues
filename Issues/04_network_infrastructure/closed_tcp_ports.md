---
category: "{==APP-CNF/NET==}"
cvss: "N/A"
---
### Puertos TCP Cerrados
Se encontró que varios puertos TCP se encuentran en estado "cerrado" en lugar de "filtrado". Esto generalmente indica que el tráfico es permitido a través del firewall, pero no hay ningún servicio escuchando en el puerto. Un atacante que haya explotado una vulnerabilidad de ejecución remota de comandos puede potencialmente vincular un shell daemon o un troyano de acceso remoto a estos puertos. {==OPTION==} Tenga en cuenta que muchos firewalls devuelven un paquete RST en respuesta a intentos de conexión al puerto TCP 113 (IDENT) por razones de compatibilidad con sistemas antiguos, por lo que este puerto frecuentemente aparece como "cerrado" incluso cuando en realidad está bloqueado por reglas del firewall.

Los puertos observados como cerrados se muestran en el escaneo de puertos del apéndice {==C==}.
#### Impacto: Medio
Un atacante podría utilizar los puertos TCP cerrados para establecer conexiones con sus servidores tras comprometer un host.
#### Probabilidad: Bajo
Si bien los puertos cerrados pueden detectarse fácilmente mediante técnicas conocidas de escaneo de puertos, este problema depende de que un atacante pueda explotar previamente una vulnerabilidad de ejecución remota de comandos.
#### Recomendación
Se recomienda investigar la configuración de los dispositivos ubicados en las direcciones IP listadas en el escaneo de puertos. Se debe descartar el tráfico hacia todos los puertos que no tengan servicios escuchando en ellos.
