---
category: "{==APP-DAT/NET==}"
cvss: "5.3"
---
### VPN PPTP Detectado
{Endpoints||Un endpoint} para conexiones VPN mediante el Protocolo de Tunelización Punto a Punto (PPTP) {fueron detectados||fue detectado} en el sistema{s||} afectado{s||} listado{s||} anteriormente.

PPTP depende de la autenticación de usuarios mediante MS-CHAPv2 (Microsoft Challenge Handshake Protocol Versión 2) y del cifrado con el algoritmo criptográficamente débil MPPE (Microsoft Point-to-Point Encryption), basado por defecto en una clave precompartida. Se puede encontrar más información sobre las vulnerabilidades de las VPN PPTP en el siguiente artículo:

[https://www.schneier.com/academic/pptp/faq.html]()

La mayoría de los endpoints VPN también soportan el Protocolo de Tunelización de Capa 2 con Cifrado IPsec (L2TP/IPsec) o VPNs SSL, que son protocolos más seguros.
#### Impacto: Medio
El tráfico interceptado podría ser descifrado mediante un ataque de fuerza bruta, especialmente si se elige una clave precompartida débil. Adicionalmente, un atacante podría utilizar el handshake de la VPN para obtener credenciales válidas y así ganar acceso a la red interna. Esto podría resultar en el compromiso total de los sistemas internos.
#### Probabilidad: Medio
Existen numerosos recursos disponibles en línea que reportan niveles de éxito extremadamente altos al romper el tráfico de comunicaciones de VPN PPTP, algunos con cerca del 100% de efectividad.
#### Recomendación
Se recomienda reemplazar el endpoint VPN PPTP por una solución L2TP/IPsec, Microsoft DirectAccess o VPN SSL, si es posible.
