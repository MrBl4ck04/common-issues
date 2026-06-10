---
category: "NET"
cvss: "5.3"
---
### Restricciones de Tráfico Saliente Insuficientes
Existen restricciones de red saliente insuficientes, ya que un gran número de puertos pudo utilizarse para acceder a un servidor externo desde la{s||} red{es||} {==interna y inalámbrica==} utilizando las {==estaciones de trabajo y laptops==} de muestra. {==OPTION==} También fue posible hacer ping a un sistema público desde las {==estaciones de trabajo y laptops==} de muestra, lo que significa que el tráfico ICMP no está restringido en el firewall perimetral de {==CLIENTNAME==}.
#### Impacto: Medio
Un atacante puede acceder a contenido arbitrario no filtrado en Internet o realizar actividades maliciosas e ilegales contra sistemas disponibles en Internet, lo que parecería provenir del personal de {==CLIENTNAME==}. Esto podría afectar la reputación e imagen pública de {==CLIENTNAME==} o causar problemas legales. {==OPTION==} Además, estos protocolos pueden utilizarse como canal de comunicación para enviar y recibir comandos a un servidor externo cuando un sistema interno es comprometido.
#### Probabilidad: Medio
Un atacante necesitaría obtener acceso a la{s||} red{es||} {==interna y inalámbrica==} para explotar este problema.
#### Recomendación
Se recomienda considerar la instalación de un Sistema de Detección de Intrusos (IDS) que realice inspección de paquetes y detecte tráfico malicioso. {==OPTION==} Se sugiere restringir el tráfico saliente desde la{s||} red{es||} {==interna y inalámbrica==} a servicios específicos, por ejemplo permitiendo acceso únicamente a HTTP y HTTPS, aunque esto solo reducirá la superficie de ataque. {==OPTION==} A menos que sea específicamente necesario, se debe denegar ICMP y todos los protocolos innecesarios en el firewall perimetral.

Se debe garantizar que exista filtrado de contenido para reducir el posible uso indebido, y que el registro de actividad esté activo para que el uso indebido pueda detectarse y rastrearse en caso de un incidente.
