---
category: "MAL"
cvss: "N/A"
---
### Bloqueo de Anuncios No Aplicado
El equipo {==laptop==} de muestra no tenía configurado ningún tipo de bloqueo de anuncios, ni a nivel local ni a nivel de red. Esto expone al sistema a intentos de comprometer el navegador a través de anuncios maliciosos, una técnica conocida como malvertising.

La mayoría de los sitios web con anuncios no los sirven directamente al usuario final, sino que utilizan una red publicitaria de terceros que acepta anuncios de empresas y los carga en el sitio web visitado. Sin embargo, muchas de estas redes no verifican adecuadamente los anuncios en busca de código malicioso, lo que resulta en anuncios maliciosos que aparecen en sitios web legítimos. El siguiente artículo del NCSC contiene más información sobre el malvertising:

[https://www.ncsc.gov.uk/blog-post/ill-make-you-offer-you-cant-refuse]()
#### Impacto: Medio
La falta de bloqueo de anuncios aumenta la probabilidad de que el usuario quede expuesto a anuncios maliciosos, que podrían intentar manipularlo socialmente para que instale malware (como botones de descarga falsos), o intentar explotar parches faltantes o plugins de navegador inseguros para comprometer directamente el sistema {==OPTION==} como los descritos en la sección {==XREFOldVersions==}.
#### Probabilidad: Bajo
Los anuncios maliciosos son comunes; sin embargo, dependen de la ingeniería social o de exploits del navegador para comprometer el sistema.
#### Recomendación
Se recomienda implementar el bloqueo de anuncios en todos los sistemas. Esto puede realizarse a nivel de red, filtrando el tráfico HTTPS o bloqueando dominios conocidos, o en los sistemas cliente mediante extensiones del navegador, que pueden instalarse a través de Group Policy en navegadores como Firefox y Chrome.
