---
category: "{==APP-DAT/NET==}"
cvss: "6.5"
---
### Servicio NNTP en Uso
El sistema afectado{s||} {están||está} ejecutando un servicio de Protocolo de Transferencia de Noticias en Red (NNTP) en texto claro en el puerto estándar TCP 119. Por defecto, el tráfico NNTP no está cifrado y, por tanto, cualquier persona que intercepte los datos que pasan entre el lector de noticias y el servidor NNTP podrá leer la comunicación en texto claro, incluyendo inicios de sesión, contraseñas y mensajes descargados.

{==HOSTS==}

Tenga en cuenta que el servidor NNTP{||es} parece{||n} estar sin uso ya que no contiene mensajes y está configurado únicamente con grupos predeterminados.
#### Impacto: Medio
Si alguien pudiera interceptar los datos que pasan en texto claro por la red, el nombre de usuario y la contraseña podrían verse comprometidos, permitiendo el acceso no autorizado al servidor. Los servicios innecesarios aumentan la superficie de ataque de un host e incrementan la probabilidad de que un atacante pueda comprometer el host.
#### Probabilidad: Bajo
Para interceptar las contraseñas en texto claro de la red, un atacante en otro host necesitaría utilizar un ataque como el de envenenamiento ARP.
#### Recomendación
Si el servicio NNTP{||s} no es requerido, se recomienda deshabilitarlo. Si es requerido, se recomienda considerar deshabilitar la comunicación en texto claro en el puerto TCP 119 y aplicar la comunicación sobre el canal cifrado en el puerto TCP 563.
