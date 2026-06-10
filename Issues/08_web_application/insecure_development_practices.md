---
category: "{==APP-XXX==}"
cvss: "6.5"
report_on_external_network_test: true
---
### Prácticas de Desarrollo Inseguras
Aunque no se realizó una revisión completa del código fuente de la aplicación web durante las pruebas, como parte de una inspección parcial del código fuente se identificaron una serie de prácticas de desarrollo potencialmente inseguras, entre ellas:

{==BULLETS==}
#### Impacto: Medio
Las prácticas de desarrollo inseguras pueden dar lugar a vulnerabilidades en la aplicación web que pueden ser difíciles de detectar únicamente desde el código fuente.
#### Probabilidad: Medio
Se identificaron varias prácticas de desarrollo inseguras en el código base, que potencialmente introducen un número de vulnerabilidades en la aplicación. Sin embargo, en muchos casos estas pueden no ser directamente explotables. {==OPTIONPHP==} PHP como lenguaje ha evolucionado considerablemente con el tiempo y, históricamente, ha sufrido una serie de vulnerabilidades; por ello, contiene un gran número de funciones heredadas que se sabe que son débiles o requieren consideraciones especiales.
#### Recomendación
Se recomienda revisar las buenas prácticas para los lenguajes y frameworks en uso y garantizar que se implementen en todo el código base. La siguiente guía del NCSC proporciona información adicional sobre la implementación de prácticas seguras a lo largo de todo el proceso de desarrollo y despliegue:

[https://www.ncsc.gov.uk/guidance/secure-development-and-deployment]()

El uso de herramientas de análisis estático como parte del pipeline de desarrollo puede ayudar a identificar código potencialmente inseguro. {==OPTIONPHP==} Una lista de herramientas de análisis de PHP habituales está disponible en la siguiente URL:

[https://github.com/ziadoz/awesome-php#code-analysis]()
