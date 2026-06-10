---
category: "UPD"
cvss: "TBC"
---
### Actualizaciones de Seguridad de Windows Ausentes
Los {==servidores/estaciones de trabajo==} muestreados listados anteriormente tienen actualizaciones de Windows pendientes. De las actualizaciones faltantes identificadas, la más antigua corresponde a {==2014==} y varias de estas actualizaciones están relacionadas con vulnerabilidades que podrían potencialmente permitir {==ejecución remota de código==}, como se muestra {==a continuación:/en el apéndice X.==}

{==MISSING_UPDATES==}

{==OPTION==} Cabe señalar que algunas actualizaciones como {==MS15-011==} y {==MS15-124==} están instaladas, pero requieren cambios de configuración para ser aplicadas de forma efectiva; consulte los avisos de seguridad de Microsoft correspondientes para más información.
#### Impacto: Alto
Los sistemas Windows dentro de la red se ven afectados por una serie de vulnerabilidades que han sido abordadas por actualizaciones de Windows pendientes. {==Las más graves de las vulnerabilidades identificadas podrían permitir el compromiso total de los sistemas afectados y potencialmente derivar en el compromiso del dominio de Active Directory.==}
#### Probabilidad: Medio
Este problema se encontró en {==todos==} los sistemas muestreados, y algunas de las vulnerabilidades identificadas son fácilmente explotables. Existen herramientas automatizadas disponibles que pueden analizar una red en busca de vulnerabilidades de Windows fácilmente explotables para comprometer un gran número de hosts en poco tiempo.
#### Recomendación
Se recomienda asegurarse de que la gestión centralizada de parches esté configurada para los sistemas Windows, que cubra todos los hosts y que las actualizaciones identificadas se apliquen con prontitud. Se sugiere también utilizar una herramienta de análisis de vulnerabilidades o de gestión de endpoints para verificar la presencia de actualizaciones de seguridad pendientes.
