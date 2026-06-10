---
category: "TBA"
cvss: "TBA"
---
### Protocolos de Comunicación en Texto Claro Permitidos
Una revisión de la configuración del dispositivo{s||} indicó que el tráfico externo que utiliza protocolos inseguros, como {==Telnet, FTP, LDAP and HTTP==}, los cuales no están cifrados, tiene permitido el paso a través del firewall{s||}. Cualquier persona que intercepte los datos que pasan entre el cliente y el servidor podrá leer la comunicación en texto claro, incluyendo cualquier información sensible, como credenciales de acceso.
#### Impacto: Medio
Si alguien logra interceptar datos que transitan por la red, como credenciales de inicio de sesión, podría obtener acceso no autorizado a dispositivos, servidores o aplicaciones. Un atacante podría aprovechar esto para continuar atacando los sistemas de la organización.
#### Probabilidad: Medio
Para interceptar contraseñas en texto claro u otra información sensible de la red, un atacante necesitaría utilizar con éxito otro tipo de ataque, como un ataque de envenenamiento ARP.
#### Recomendación
Se recomienda utilizar únicamente protocolos y servicios de comunicación cifrados. {==OPTION Replace the Telnet services with a more secure protocol such as SSH. Replace clear-text FTP services with a more secure protocol such as SFTP, or tunnel FTP over SSL. Enforce websites to use HTTPS with a digital certificate signed by a trusted Certificate Authority==}.
