---
category: "CRY"
cvss: "4.6"
---
### Uso de Protocolo Inseguro en Sistema Core
Las credenciales utilizadas para la autenticación del sistema core de la organización son transmitidas en texto claro a través de la red. Un atacante conectado a la red interna puede interceptar el tráfico y obtener las credenciales de acceso al sistema principal.

{==Evidencia de los paquetes capturados con las credenciales en texto claro==}
#### Impacto: Medio
Un atacante puede interceptar las credenciales usando técnicas como un ataque Man-In-The-Middle (MITM) y así ganar acceso no autorizado al sistema core, comprometiendo la confidencialidad e integridad de la información gestionada.
#### Probabilidad: Medio
Un atacante necesitaría tener acceso a la red interna del cliente. Una vez dentro de la red, la interceptación de tráfico no cifrado es trivial con herramientas disponibles públicamente.
#### Recomendación
Se recomienda el uso de protocolos de comunicación seguros que cifren el canal de transmisión (por ejemplo, TLS/SSL), o en su defecto cifrar la contraseña en el lado del cliente antes de transmitirla para los procesos de autenticación. Contactar al proveedor del sistema core para obtener una versión que implemente comunicaciones cifradas.
