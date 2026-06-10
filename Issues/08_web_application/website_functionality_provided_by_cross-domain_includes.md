---
category: "APP-CNF"
cvss: "N/A"
---
### Funcionalidad del Sitio Web Proporcionada por Inclusiones entre Dominios
El sitio web afectado incluye funcionalidad proporcionada por scripts de terceros, obtenidos de dominios fuera del control de {==CLIENTNAME==}. Estos incluyen {==fuentes, reCAPTCHA y scripts de analítica==} de las siguientes URLs:

{==URL LIST==}

{==OPTION==} Nótese que la {==lista o URL==} anterior puede no ser exhaustiva, ya que es posible que se carguen más scripts dinámicamente en otras páginas web o scripts.
#### Impacto: Medio
Cualquier problema de seguridad que afecte a los scripts incluidos podría potencialmente utilizarse para atacar el sitio web. Si los dominios de terceros que alojan los scripts son comprometidos, esto podría derivar en daños reputacionales para {==CLIENTNAME==}.
#### Probabilidad: Bajo
El tercero que aloja {==estos scripts==} tendría que verse comprometido para que este problema afecte al sitio web.
#### Recomendación
Se recomienda realizar una evaluación de riesgos para determinar la exposición potencial que podría derivarse de incluir recursos de terceros en los sitios web de {==CLIENTNAME==}, y garantizar que existan procesos para revisar periódicamente dicho contenido.

Considerar incorporar un hash de cualquier script incluido en el atributo "integrity" de la etiqueta script, para asegurar que si algún script cambia respecto a su forma original incluida, no sea cargado por el sitio web. Para más información, véase el siguiente artículo:

[https://developer.mozilla.org/en-US/docs/Web/Security/Subresource_Integrity]()

{==OPTION==} Nótese que la integridad de subrecursos no es compatible cuando los recursos se generan dinámicamente, como es el caso de {==Google Fonts==}. En tales casos, considerar alojar los recursos localmente en el sitio web.
