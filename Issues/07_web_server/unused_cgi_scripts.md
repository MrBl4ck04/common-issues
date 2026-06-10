---
category: "APP-CNF"
cvss: "N/A"
report_on_external_network_test: true
---
### Scripts CGI No Utilizados
{Los sitios web afectados||El sitio web afectado} {contienen||contiene} varios scripts CGI no utilizados, que parecen ser de una instalación predeterminada de cPanel. A continuación se listan algunos ejemplos.

{==URLs==}
#### Impacto: Bajo
Muchos de estos scripts han tenido vulnerabilidades históricas; sin embargo, al no estar configurados, pueden no ser fácilmente explotables.
#### Probabilidad: Medio
Estos scripts son bien conocidos y serían descubiertos rápidamente por herramientas automatizadas.
#### Recomendación
Eliminar estos scripts del servidor y revisar los procesos de control de cambios para garantizar que los scripts predeterminados no queden en los sistemas de producción.
