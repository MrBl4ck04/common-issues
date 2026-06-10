---
category: "CNF"
cvss: "8.6"
---
### Servidor DNS Vulnerable a Denegación de Servicio Distribuido
El servidor del Sistema de Nombres de Dominio (DNS) en {==IPADDRESS==} puede ser utilizado en un ataque de denegación de servicio distribuido (DDoS), ya que responde a cualquier solicitud. Es posible consultar los servidores de nombres (NS) de la zona raíz (".") y obtener una respuesta mayor que la solicitud original. Mediante la suplantación de la dirección IP de origen, un atacante remoto puede aprovechar esta amplificación para lanzar un ataque de denegación de servicio contra un host de terceros utilizando el servidor DNS remoto.
#### Impacto: Bajo
El ataque DDoS no sería contra este host, sino que lo utilizaría para atacar a otro. Esto podría afectar la reputación de {==CLIENTNAME==}.
#### Probabilidad: Medio
Estos ataques son fáciles de ejecutar y ocurren con regularidad.
#### Recomendación
Se recomienda revisar la configuración segura de BIND para la prevención de DDoS:

[https://www.cymru.com/Documents/secure-bind-template.html]()
