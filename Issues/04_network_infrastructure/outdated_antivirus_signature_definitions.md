---
category: "MAL"
cvss: "5.3"
comment: |
  Decrease likelihood depending on how common this finding is on systems within the tested environment.
---
### Definiciones de Firmas Antivirus Desactualizadas
Los siguientes hosts ejecutaban definiciones de firmas antivirus desactualizadas. Aunque estas definiciones deben actualizarse diariamente, las últimas definiciones tenían varios {==días/semanas/años==} de antigüedad en varios hosts.

{==TABLE==}

{==OPTION==} Tenga en cuenta que, debido al gran número de servidores y estaciones de trabajo dentro del alcance de la prueba, se utilizó un enfoque de muestreo, por lo que otros hosts podrían tener definiciones desactualizadas.
#### Impacto: Alto
Las definiciones del antivirus están desactualizadas, lo que significa que las firmas de virus publicadas desde la última actualización no estarán incluidas en el software. Esto podría resultar en que los sistemas sean infectados con malware conocido.
#### Probabilidad: Medio
Una base de datos antivirus desactualizada no detectará el malware conocido identificado después de la fecha de publicación de la base de datos. {==OPTION==} Sin embargo, la mayoría de los sistemas en la red de {==CLIENTNAME==} tenían firmas antivirus actualizadas.
#### Recomendación
Se recomienda garantizar que todos los sistemas estén configurados para recibir actualizaciones automáticas de las definiciones del antivirus y del software antivirus en cuanto estén disponibles. Se debe establecer un proceso para supervisar o alertar sobre los hosts activos sin actualizaciones de definiciones recientes, de modo que los problemas puedan ser evaluados y corregidos.
