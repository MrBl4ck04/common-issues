---
category: "CNF"
cvss: "TBA"
---
### Algoritmo Débil de Cifrado de Contraseñas y Claves
Se identificó el uso de claves Cisco tipo 7 {==add key and password type 5 too if implemented==} y contraseñas tipo 7 para {==TACACS+, BGP neighbours, HSRP, OSPF and==} cuentas administrativas en los dispositivos indicados anteriormente.

{=examples=}

{==Additionally, Cisco type 5 password was also used on some devices:==}

{=examples=}

Estos algoritmos de cifrado no son seguros y no deberían utilizarse, ya que las claves asociadas pueden ser fácilmente descifradas, como se explica en la siguiente guía:

https://community.cisco.com/t5/networking-knowledge-base/understanding-the-differences-between-the-cisco-password-secret/ta-p/3163238

{==Some devices do not support type 8 and 9 in which case the device has to be upgraded, additionally HSRP, OSPF, and BGP Type 8 & Type 9 are not supported on some models too.==}
#### Impacto: Alto
En caso de que una contraseña cifrada administrativa sea obtenida y descifrada, un atacante podría comprometer completamente el dispositivo de red{s||}. Esto podría permitirle lanzar ataques adicionales contra la red de {==client==}.
#### Probabilidad: Bajo
El algoritmo de cifrado tipo 7 puede ser descifrado fácilmente. Sin embargo, el atacante necesitaría tener acceso a la configuración del dispositivo para obtener la contraseña cifrada.
#### Recomendación
Se recomienda utilizar contraseñas de tipo 9 según las recomendaciones de Cisco en la siguiente URL:

https://www.cisco.com/c/en/us/support/docs/ip/access-lists/13608-21.html#anc50
