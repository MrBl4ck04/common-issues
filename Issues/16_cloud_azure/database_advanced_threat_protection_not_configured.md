---
category: "MAL"
cvss: "N/A"
---
### Protección Avanzada contra Amenazas de Base de Datos No Configurada
{== OPTION As with all cloud issues, be careful of recommending vendors paid features. This issue relates to a paid feature. Depending on the customers scenario you may wish to make this an informational issue and change the wording to say that this is available if they want it.==}

La base de datos "{==DATABASE NAME==}" no utiliza la opción "Advanced Threat Protection" (ATP) ofrecida por Microsoft, como se muestra en la captura de pantalla a continuación. ATP detecta actividades anómalas que indican intentos inusuales y potencialmente dañinos de acceder o explotar la base de datos.

{==XREF_SCREENSHOT==}
#### Impacto: Medio
Los ataques a la base de datos principal podrían no ser detectados de manera oportuna, lo que podría tener consecuencias graves para {==CLIENTNAME==}.
#### Probabilidad: Bajo
Un atacante necesitaría explotar otra vulnerabilidad para aprovechar este problema.
#### Recomendación
Se recomienda habilitar la opción "Advanced Threat Protection" en los activos críticos de Azure. Puede encontrar más información en el siguiente enlace:

[https://docs.microsoft.com/en-us/azure-advanced-threat-protection/what-is-atp]()
