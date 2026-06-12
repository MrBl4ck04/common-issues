---
category: "NET-FW"
cvss: "6.5"
---
### El Firewall Permite Tráfico SMB Saliente — Posible Robo de Hashes NTLM
El firewall perimetral o de red no bloquea el tráfico SMB saliente en los puertos TCP/UDP 445 y 139. Un atacante que logre engañar a un usuario o proceso del sistema para que acceda a una ruta UNC (`\\attacker-ip\share`) puede capturar los hashes NTLM de autenticación. Estos hashes pueden ser descifrados offline o utilizados en ataques de tipo "pass-the-hash" para suplantar la identidad de la víctima en otros sistemas de la red.

{==PROOF OF CONCEPT - e.g., Responder/Inveigh capture showing intercepted NTLM hash==}
#### Impacto: Medio
Un atacante que capture un hash NTLMv2 podría intentar descifrarlo mediante ataques de diccionario o fuerza bruta. Si lo consigue, obtendrá las credenciales en texto plano del usuario. Alternativamente, podría utilizar el hash directamente para autenticarse en otros sistemas que soporten autenticación NTLM, potencialmente escalando privilegios si la cuenta comprometida tiene permisos de administrador.
#### Probabilidad: Medio
La explotación requiere que un usuario sea engañado para acceder a una ruta UNC controlada por el atacante (por ejemplo, mediante un archivo Office con una imagen remota, un correo electrónico de phishing, o una página web con un recurso externo). Herramientas como Responder automatizan la captura de hashes NTLM. La falta de restricción en el firewall convierte cualquier vector de inyección UNC en un riesgo real.
#### Recomendación
Se recomienda configurar el firewall perimetral y los firewalls de host para bloquear el tráfico SMB saliente en los puertos TCP 445, TCP 139 y UDP 137/138 hacia Internet y hacia redes no confiables. Adicionalmente, considerar la implementación de SMB signing obligatorio y la deshabilitación de NTLMv1 en la política de dominio.
