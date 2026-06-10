---
category: "{==APP-DAT/NET==}"
cvss: "6.5"
---
### El Servicio SMTP Admite Autenticación en Texto Claro
El servicio SMTP{||s} (Protocolo Simple de Transferencia de Correo) listado anteriormente anuncia que admite autenticación en texto plano.

{==POC==}
#### Impacto: Medio
Si alguien pudiera interceptar los datos que pasan en texto claro por la red, el nombre de usuario y la contraseña podrían verse comprometidos, permitiendo el acceso no autorizado al servidor SMTP. Como resultado, un atacante podría enviar correos spam y correos de phishing.
#### Probabilidad: Bajo
Para interceptar las contraseñas en texto claro de la red, un atacante en otro host necesitaría utilizar un ataque como el de envenenamiento ARP.
#### Recomendación
Se recomienda implementar autenticación cifrada mediante STARTTLS, y migrar el servicio de envío autenticado a una interfaz de envío de mensajes dedicada y conforme a RFC en el puerto 587, según lo definido por RFC 6409.

El siguiente artículo analiza STARTTLS con más detalle:

[https://en.wikipedia.org/wiki/STARTTLS]()
