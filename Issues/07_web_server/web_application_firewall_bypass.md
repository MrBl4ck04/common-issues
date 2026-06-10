---
category: "APP-CNF"
cvss: "6.5"
---
### Evasión del Firewall de Aplicaciones Web
{Los sitios web probados utilizan||El sitio web probado utiliza} un firewall de aplicaciones web (WAF) {==WAF NAME==} para brindar protección contra diversos tipos de ataques. Sin embargo, {los servidores web||el servidor web} de origen que alojan {los sitios web||el sitio web} en {==URLs==} pueden descubrirse {==utilizando herramientas de código abierto==}.

Se descubrieron {los servidores web||el servidor web} listados a continuación que alojan {los sitios web||el sitio web}. {Estos servidores web||Este servidor web} permitían solicitudes desde cualquier dirección IP, lo que significa que un atacante puede evadir el WAF accediendo directamente {a las direcciones IP||a la dirección IP}.

{==LIST IP addresses==}
#### Impacto: Medio
Un atacante podría intentar explotar vulnerabilidades del sitio web sin ser bloqueado por el WAF {==XREF XSS, SQLi, etc.==}.
#### Probabilidad: Medio
Intentar evadir las restricciones del WAF es esencial en cualquier estrategia de ataque, y descubrir {las direcciones IP de los servidores de origen||la dirección IP del servidor de origen} {==utilizando herramientas de código abierto==} es sencillo.
#### Recomendación
Restringir el acceso directo a todos los servidores de origen a las direcciones IP de confianza del WAF a nivel de firewall. Esto garantizará que todas las solicitudes {de los sitios web||del sitio web} deban pasar primero a través del WAF.
