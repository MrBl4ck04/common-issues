---
category: "APP-CNF"
cvss: "5.3"
report_on_external_network_test: true
---
### El Archivo robots.txt Expone Carpetas No Permitidas
{Los archivos robots.txt||El archivo robots.txt} de {los sitios web afectados||el sitio web afectado} {se utilizan||se utiliza} para especificar qué archivos debe o no debe indexar un robot de motor de búsqueda. El contenido {de los archivos robots.txt||del archivo robots.txt} se muestra a continuación.

https://{==site==}/robots.txt
```
{==CONTENTS==}
```

{==OPTION==} Nótese que este archivo parece ser el archivo robots.txt predeterminado para {==DRUPAL==}
#### Impacto: Bajo
Esta información puede ser útil para un atacante que puede verificar si estos archivos o carpetas existen y encontrar si hay archivos vulnerables o información sensible en ellos.
#### Probabilidad: Medio
Examinar los archivos robots.txt es una técnica común de recopilación de información utilizada por los atacantes, y muchas herramientas automatizadas detectarán este archivo.
#### Recomendación
Realizar una evaluación de riesgos para determinar si estas rutas deben incluirse en el archivo robots.txt y si el riesgo asociado con listarlas allí es aceptable. La etiqueta meta "ROBOTS" puede utilizarse en páginas sensibles para evitar que sean indexadas y para no incluirlas en el archivo robots.txt. Ver la siguiente página para más información:

[https://www.robotstxt.org/meta.html]()
