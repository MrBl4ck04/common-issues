---
category: "APP-CNF"
cvss: "5.3"
report_on_external_network_test: true
---
### No Se Detectó Archivo robots.txt
{Los sitios web afectados||El sitio web afectado} no {utilizan||utiliza} un archivo robots.txt para evitar la indexación automatizada por parte de motores de búsqueda como Google y Bing.
#### Impacto: Medio
El contenido del sitio web que podría no ser apropiado para la indexación por motores de búsqueda podría quedar disponible en los resultados de búsqueda. Esto podría tener un impacto posterior en la confidencialidad.
#### Probabilidad: Bajo
Siempre que existan procedimientos adecuados de control de acceso y gestión de cambios, es poco probable que se exponga contenido inapropiado de esta manera. {==OPTION==} Durante las pruebas, no se descubrió contenido inapropiado.
#### Recomendación
Considerar incluir un archivo robots.txt en {los sitios web||el sitio web} que liste rutas específicas apropiadas para la indexación por motores de búsqueda. Nótese que el uso de reglas de exclusión puede revelar carpetas del sitio web potencialmente sensibles a los atacantes que de otro modo habrían pasado desapercibidas. En su lugar, considerar utilizar la etiqueta meta "ROBOTS" o la cabecera HTTP "X-Robots-Tag" en las páginas sensibles para evitar que sean indexadas y para no incluirlas en el archivo robots.txt. Ver la siguiente página para más información:

[https://developers.google.com/search/docs/crawling-indexing/robots-meta-tag]()

Nótese también que si bien algunos motores de búsqueda respetan los archivos robots.txt, no todos lo hacen, y el uso de un archivo robots.txt no impedirá el uso de un "spider" automatizado en el sitio web.

Más información sobre los archivos robots.txt se puede encontrar en la siguiente URL:

[https://www.robotstxt.org]()
