---
category: "{==APP-CNF/NET==}"
cvss: "N/A"
---
### Servicio RDP Accesible Externamente
El servicio Windows Remote Desktop Protocol (RDP) está disponible en los sistemas afectados{||} en el puerto TCP {==3389==}. Los posibles ataques contra este servicio incluyen:

 * Adivinanza de contraseñas
 * Acceso externo no autorizado mediante credenciales legítimas
 * Ataque de intermediario (man in the middle)
 * Filtración de información relacionada con nombres de usuario, nombres de host y dominios en uso.
#### Impacto: Alto
Un atacante que adivine u obtenga credenciales válidas podría autenticarse en el sistema, lo que podría permitirle acceso directo a la red interna de {==CLIENTNAME==}. Esto podría resultar en que el atacante acceda, modifique o cifre información potencialmente sensible, o intente escalar privilegios o realizar ataques adicionales.
#### Probabilidad: Medio
Los servicios RDP expuestos externamente son un objetivo común para el ransomware y otros atacantes. Un atacante aún necesitaría adivinar u obtener una contraseña o llevar a cabo un ataque de intermediario.
#### Recomendación
Se recomienda deshabilitar este servicio si no es necesario externamente. Si se requiere acceso a escritorio remoto desde el exterior, idealmente solo debe accederse a través de una conexión VPN. Como mínimo, modificar las reglas del firewall para permitir el acceso únicamente desde direcciones IP de confianza.
