---
category: "{==APP-DAT/NET==}"
cvss: "6.5"
---
### Servicios XDMCP y X Server Remoto en Uso
El sistema afectado{s||} permite conexiones remotas a XDMCP y X Server en el puerto UDP {==177==} y el puerto TCP {==6003==} respectivamente. Estos son protocolos potencialmente inseguros en el sentido de que no están cifrados por defecto. Cualquier persona que intercepte los datos que pasan entre el cliente y el servidor podrá leer la comunicación en texto claro, incluyendo inicios de sesión y contraseñas.
#### Impacto: Medio
Si alguien pudiera interceptar los datos que pasan en texto claro por la red, el nombre de usuario y la contraseña podrían verse comprometidos, permitiendo el acceso no autorizado al host.
#### Probabilidad: Bajo
Para interceptar las contraseñas en texto claro de la red, un atacante en otro host necesitaría utilizar un ataque como el de envenenamiento ARP.
#### Recomendación
Se recomienda considerar filtrar el acceso remoto a estos servicios si no es necesario. Alternativamente, forzar que las conexiones sean tunelizadas sobre SSL.
