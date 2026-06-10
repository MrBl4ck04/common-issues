---
category: "LOG"
cvss: "N/A"
---
### Registro y Monitoreo Potencialmente Insuficientes
La revisión del portal de AWS reveló que no se han creado trails en CloudTrail. De forma predeterminada, AWS retiene los eventos de CloudTrail durante 90 días; sin embargo, la creación de un trail permitiría a {==CLIENTNAME==} retener los registros de auditoría por periodos más prolongados, en línea con la política de retención de registros de la organización. Además, el uso de trails permitiría a {==CLIENTNAME==} realizar diversas actividades sobre los registros de auditoría, como alertas automatizadas mediante métricas de eventos.

La revisión de las alarmas y métricas de eventos de CloudWatch reveló que no se están utilizando para monitorear automáticamente los registros de eventos, alertar al personal relevante sobre posibles incidentes de seguridad ni, cuando corresponda, responder automáticamente a posibles incidentes de seguridad.
#### Impacto: Medio
Los registros de eventos de CloudTrail solo se retienen durante 90 días, lo que podría dificultar una investigación forense iniciada después de ese período.

Un monitoreo, alertas y respuesta automatizada a incidentes insuficientes podrían resultar en que los incidentes de seguridad no sean identificados ni atendidos de manera oportuna.
#### Probabilidad: Bajo
La retención insuficiente de registros de auditoría, el monitoreo y las alertas solo representarían un problema si ocurriera un incidente de seguridad. Para la mayoría de las organizaciones, un período de retención de registros de 90 días es aceptable.
#### Recomendación
Se recomienda configurar un trail de CloudTrail y un sistema automatizado de monitoreo y alertas. {==CLIENTNAME==} debería considerar como mínimo configurar alertas para los siguientes eventos:

 * Fallos de autenticación en la Consola de Administración de AWS
 * Inicio de sesión en la Consola de Administración de AWS sin MFA
 * Uso de la cuenta root
 * Cambios en políticas de IAM
 * Cambios en la configuración de CloudTrail y CloudWatch
 * Cambios en la VPC
 * Cambios en las listas de control de acceso de red y grupos de seguridad
 * Cambios en las políticas de buckets S3

Consulte la siguiente documentación de AWS para obtener más información:

[https://docs.aws.amazon.com/awscloudtrail/latest/userguide/how-cloudtrail-works.html]()

Considere configurar alarmas y métricas de eventos de CloudWatch relevantes para la organización y el entorno, con el fin de automatizar el monitoreo de registros de auditoría, alertar al personal relevante sobre posibles incidentes de seguridad y, cuando corresponda, implementar respuestas automatizadas a incidentes, como deshabilitar automáticamente cuentas potencialmente comprometidas. Consulte la documentación de AWS CloudWatch para obtener más información:

[https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/WhatIsCloudWatch.html]()

Consulte la siguiente documentación de AWS para obtener más información sobre cómo automatizar la respuesta a incidentes mediante Lambda en respuesta a un evento de CloudWatch:

[https://aws.amazon.com/premiumsupport/knowledge-center/lambda-automate-tasks/]()
