---
category: "PRC"
cvss: "N/A"
---
### Servicio AWS Trusted Advisor No Utilizado
Hay varias recomendaciones de seguridad pendientes en el servicio AWS Trusted Advisor de Amazon Web Services, lo que indica que este no está siendo monitoreado de manera suficiente, como se muestra a continuación:

{==NOTE: UPDATE REGION CODE IN URL BELOW==}
[https://console.aws.amazon.com/trustedadvisor/home?region=REGION-CODE#/dashboard]()
{==SCREENSHOT==}
#### Impacto: Alto
La infraestructura de AWS de {==CLIENTNAME==} podría no estar suficientemente reforzada, lo que podría derivar en acceso no autorizado a servicios de AWS, como los buckets S3.
#### Probabilidad: Bajo
Es probable que las configuraciones incorrectas que afectan la seguridad, el rendimiento o los costos no sean identificadas ni corregidas de manera oportuna.
#### Recomendación
Se recomienda revisar e implementar periódicamente las recomendaciones de seguridad proporcionadas por AWS Trusted Advisor. CloudWatch de AWS puede utilizarse para detectar y reaccionar ante cambios en el estado de las verificaciones de Trusted Advisor. Puede encontrar más información al respecto en el siguiente enlace:

[https://docs.aws.amazon.com/awssupport/latest/user/cloudwatch-events-ta.html]()

Además, descarte las recomendaciones innecesarias dentro del panel de Trusted Advisor para garantizar un monitoreo de seguridad eficaz.
