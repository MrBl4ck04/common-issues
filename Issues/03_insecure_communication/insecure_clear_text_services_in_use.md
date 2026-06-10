---
category: "{==APP-DAT/NET==}"
cvss: "6.5"
---
### Servicios Inseguros en Texto Claro en Uso
Se observó que varios hosts ejecutaban servicios inseguros en puertos estándar. Estos servicios son inseguros en el sentido de que no están cifrados. Cualquier persona que intercepte los datos que pasan entre el cliente y el servidor podrá leer la comunicación en texto claro, incluyendo inicios de sesión y contraseñas.

Estos servicios se listan a continuación:

{==LIST OF HOSTS WITH TELNET/FTP/HTTP/VNC==}
#### Impacto: Medio
La información sensible que circula en texto claro por la red podría verse comprometida, permitiendo potencialmente el acceso no autorizado a los servicios afectados.
#### Probabilidad: Bajo
Un atacante en otro host de la misma red necesitaría realizar un ataque de man-in-the-middle, como el envenenamiento ARP.
#### Recomendación
Se recomienda reemplazar los servicios inseguros con protocolos más seguros. {==OPTION Los servicios Telnet deberían reemplazarse con SSH, FTP debería reemplazarse con SFTP, y HTTP debería reemplazarse con HTTPS configurado con un certificado válido.==}
Si esto no es posible, se recomienda considerar envolver la comunicación del servicio utilizando un protocolo de cifrado, como TLS.
