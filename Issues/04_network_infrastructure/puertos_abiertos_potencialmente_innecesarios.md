---
category: "NET"
cvss: "3.3"
report_on_external_network_test: true
---
### Puertos Abiertos Potencialmente Innecesarios
{El equipo||Los equipos} afectado{||s} expone{||n} potencialmente puertos innecesarios que dan acceso a servicios que no corresponden a su función principal. {==Describe los puertos/servicios encontrados==}

La presencia de múltiples servicios abiertos puede facilitar a un atacante la identificación de vectores alternativos de intrusión en caso de existir vulnerabilidades conocidas en cualquiera de ellos.
#### Impacto: Bajo
Los puertos abiertos de servicios innecesarios proveen una mayor superficie de ataque contra el servidor afectado. Además, los atacantes pueden utilizarlos con fines de túnel para establecer una puerta trasera al servidor.
#### Probabilidad: Medio
Aunque un atacante puede utilizar varias herramientas de escaneo de puertos disponibles públicamente para identificar estos servicios, para explotarlos tendría que encontrar una vulnerabilidad en el servidor.
#### Recomendación
Los puertos innecesarios no deben estar expuestos a la red {==externa/interna==} y deben ser filtrados por el firewall. Si se requiere acceso a estos puertos, considerar modificar las reglas del firewall para permitir el acceso solo desde direcciones IP confiables mediante una Lista Blanca de Acceso.
