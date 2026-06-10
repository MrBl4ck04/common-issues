---
category: "{==APP-DAT/NET==}"
cvss: "6.5"
---
### Servicio VNC en Uso
El sistema afectado{s||} {están||está} ejecutando el servicio VNC en el puerto indicado.

VNC es un protocolo inseguro en el sentido de que no está cifrado por defecto. Cualquier persona que intercepte los datos que pasan entre el cliente VNC y el servidor VNC podrá leer la comunicación en texto claro, incluyendo las credenciales ingresadas, además de poder espiar o interactuar con la sesión del usuario actualmente conectado.
#### Impacto: Medio
Si alguien pudiera interceptar los datos que pasan en texto claro por la red, datos sensibles como credenciales podrían verse comprometidos, permitiendo el acceso no autorizado al sistema afectado.
#### Probabilidad: Bajo
Para interceptar las contraseñas en texto claro de la red, un atacante en otro host necesitaría utilizar un ataque como el de envenenamiento ARP.
#### Recomendación
Se recomienda considerar reemplazar la implementación VNC actual con una que soporte cifrado, o utilizar un mecanismo alternativo de administración remota como el Protocolo de Escritorio Remoto (RDP) de Microsoft.
