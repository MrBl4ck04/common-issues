---
category: "UPD"
cvss: "9.8"
---
### Windows Server 2003 Ya No Tiene Soporte
El servidor afectado{s||} parece{||n} estar ejecutando Microsoft Windows Server 2003{==, aunque la versión específica y el nivel de parches no pueden identificarse de forma positiva==}.

{==HOSTS==}

El soporte de Windows Server 2003 finalizó el 14 de julio de 2015 y el producto ahora se clasifica como obsoleto y no recibirá más actualizaciones de seguridad.
#### Impacto: Alto
No se proporcionarán más actualizaciones para este sistema operativo, y el software será cada vez más vulnerable a ataques con el paso del tiempo. Existen varias vulnerabilidades explotables de forma remota en Windows Server 2003 para las cuales el código de exploit está disponible públicamente.
#### Probabilidad: Alto
Windows Server 2003 es un sistema operativo extremadamente extendido y es probable que sea cada vez más atacado activamente con el paso del tiempo. Identificar el sistema operativo es sencillo{==, ya que la versión puede deducirse de los encabezados de respuesta HTTP de IIS (véase el problema XREF)==}.
#### Recomendación
Se recomienda considerar la actualización a un sistema operativo más reciente a la brevedad posible. Las opciones actualmente compatibles incluyen Windows Server 2016 y Windows Server 2019. Tenga en cuenta que Windows Server 2008, Windows Server 2008 R2, Windows Server 2012 y Windows Server 2012 R2 se encuentran actualmente en soporte extendido. Estos alcanzarán el fin de vida en enero de 2020 y octubre de 2023, respectivamente, por lo que no se recomienda actualizar a estas versiones a menos que sea estrictamente necesario.

El siguiente enlace del NCSC proporciona directrices de mitigación a corto plazo para organizaciones que no pueden migrar desde software obsoleto a tiempo:

[https://www.ncsc.gov.uk/guidance/obsolete-platforms-security-guidance]()

Tenga en cuenta que algunas aplicaciones heredadas, como las basadas en Classic ASP o versiones antiguas de Microsoft .NET Framework, pueden no funcionar en sistemas operativos más recientes, por lo que debe incluirse tiempo adecuado de prueba y desarrollo en cualquier plan de migración.
