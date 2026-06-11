---
category: "NET"
cvss: "3.2"
---
### Enumeración de Usuarios SSH
Es posible enumerar usuarios válidos en el servicio SSH de los sistemas afectados. El servicio responde de manera diferente ante nombres de usuario válidos e inválidos, lo que permite a un atacante determinar qué cuentas existen en el sistema sin necesidad de autenticarse.

{==Evidencia de la respuesta diferenciada del servicio SSH ante usuarios válidos e inválidos==}
#### Impacto: Medio
Un atacante puede enumerar usuarios válidos en el servicio SSH del servidor y, en base a estos nombres de usuario, realizar ataques de fuerza bruta o password guessing sobre los equipos afectados.
#### Probabilidad: Bajo
Un atacante necesitaría tener acceso a la red interna del cliente para realizar esta enumeración.
#### Recomendación
- Restringir el acceso al puerto SSH (22) mediante firewall, permitiendo únicamente desde direcciones IP de confianza.
- Adoptar el uso exclusivo de claves públicas para la autenticación SSH, deshabilitando la autenticación por contraseña en la configuración del servicio (`PasswordAuthentication no`).
- Actualizar OpenSSH a la versión más reciente para mitigar vulnerabilidades conocidas de enumeración de usuarios.
- Seguir las mejores prácticas de seguridad descritas en la guía de Mozilla para OpenSSH: [https://infosec.mozilla.org/guidelines/openssh.html]()
