---
category: "TBC"
cvss: "TBC"
---
### Sistemas Operativos Sin Soporte
La revisión del dominio Active Directory "{==FQDN.domain==}" y el {==muestreo de==} servidores mostró que los sistemas afectados{s} {están||está} ejecutando {||un} sistema{s||} operativo{s||} sin soporte, como {==Windows XP, Windows 7, Windows Server 2008/2008 R2 y Windows 10 1809==}, y aún se encontraban activos.

{==HOSTS==}

El soporte extendido de Windows 7 y Windows Server 2008 R2 finalizó el 14 de enero de 2020 y el producto ahora se clasifica como obsoleto y no recibirá más actualizaciones de seguridad.
De manera similar, el soporte para Windows 10 1809 finalizó el 10 de noviembre de 2020.
#### Impacto: Alto
No se proporcionarán más actualizaciones para este{||os} sistema{||s} operativo{||s}, y el software será cada vez más vulnerable a ataques con el paso del tiempo. {==Existen varias vulnerabilidades explotables de forma remota en Windows XP para las cuales el código de exploit está disponible públicamente==}.
#### Probabilidad: Alto
Este{||os} sistema{||s} operativo{||s} {es||son} probable{||} de ser cada vez más atacado{||s} activamente con el paso del tiempo. {==OPTION==} Además, existen varias vulnerabilidades explotables de forma remota en cada uno de estos sistemas para las cuales el código de exploit está disponible públicamente, algunas de las cuales pueden conducir a la ejecución remota de código y al compromiso total del sistema afectado{||s}.
#### Recomendación
Se recomienda considerar la actualización a sistemas operativos con soporte a la brevedad posible. Las opciones actualmente compatibles incluyen {==Windows Server 2016, Windows Server 2019 y Windows Server 2022 para servidores, y Windows 10 y Windows 11 21H2 en adelante para estaciones de trabajo.==}

El siguiente enlace del NCSC proporciona directrices de mitigación a corto plazo para organizaciones que no pueden migrar desde software obsoleto a tiempo:

[https://www.ncsc.gov.uk/guidance/obsolete-platforms-security-guidance]()

Tenga en cuenta también que muchas aplicaciones heredadas requerirán cambios específicos en la configuración del sistema operativo antes de poder ejecutarse correctamente en las últimas versiones compatibles de Windows.
