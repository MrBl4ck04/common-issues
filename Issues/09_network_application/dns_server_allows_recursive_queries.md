---
category: "CNF"
cvss: "5.3"
---
### Servidor DNS Permite Consultas Recursivas
El servicio de Sistema de Nombres de Dominio (DNS) en {==IPADDRESS==} permite consultas recursivas. Esto significa que cualquier persona desde cualquier ubicación remota puede utilizar estos servidores para resolver nombres de terceros. Esto también puede emplearse para llevar a cabo un ataque de denegación de servicio distribuido.
#### Impacto: Bajo
Cualquier persona puede utilizar el servicio DNS como un servicio público de resolución de nombres. El servicio también puede ser empleado para un ataque de denegación de servicio distribuido.
#### Probabilidad: Medio
Es sencillo determinar si los servidores DNS permiten consultas recursivas.
#### Recomendación
Se recomienda restringir las consultas recursivas únicamente a los hosts que deban utilizar estos servidores de nombres, como los de la red LAN conectada a ellos.
