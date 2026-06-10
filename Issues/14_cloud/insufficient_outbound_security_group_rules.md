---
category: "NET"
cvss: "3.7"
---
### Reglas de Grupo de Seguridad de Salida Insuficientes
{==OPTION==} Aunque las reglas de firewall de entrada estaban habilitadas, la revisión de los grupos de seguridad reveló que no existe ninguna restricción para el tráfico saliente. A continuación se muestra un ejemplo:

{==[SCREENSHOT OF SECURITY GROUP WITH ALL:ALL ALLOWED]==}
#### Impacto: Medio
El tráfico saliente sin restricciones permitiría a un atacante establecer una conexión desde un servidor comprometido en la infraestructura de {==BACKEND==} {==CLIENTNAME==} hacia un servidor en Internet bajo el control del atacante. Esta conexión puede utilizarse para controlar remotamente los sistemas de {==CLIENTNAME==} y para exfiltrar datos fuera de la infraestructura de backend.
#### Probabilidad: Bajo
El acceso saliente a través del firewall no tiene restricciones. Sin embargo, para que alguien pueda aprovechar esto y comprometer la red {==NAME==}, primero necesitaría obtener un punto de entrada inicial en la red de backend mediante la explotación de otra vulnerabilidad.
#### Recomendación
Se recomienda aplicar restricciones apropiadas a todo el tráfico que atraviese las redes y sistemas de {==CLIENTNAME==}. Considere también aislar completamente los sistemas del dominio {==DOMAINNAME==} si no requieren acceso a Internet. Si el acceso a Internet es necesario, por ejemplo para descargar actualizaciones de Windows, considere restringir el acceso a destinos específicos.

{==OPTION AZURE==} Puede encontrar más información sobre las mejores prácticas de seguridad de red en Azure en el siguiente enlace:

[https://docs.microsoft.com/en-us/azure/security/azure-security-network-security-best-practices](https://docs.microsoft.com/en-us/azure/security/azure-security-network-security-best-practices)

{==OPTION AWS==} Puede encontrar más información sobre las mejores prácticas de seguridad de red en AWS en el siguiente enlace:

[https://aws.amazon.com/whitepapers/aws-security-best-practices/](https://aws.amazon.com/whitepapers/aws-security-best-practices/)

Los grupos de seguridad de AWS también están documentados en el siguiente enlace:

{==OPTION VPC==}[https://docs.aws.amazon.com/vpc/latest/userguide/VPC_SecurityGroups.html](https://docs.aws.amazon.com/vpc/latest/userguide/VPC_SecurityGroups.html)
{==OPTION EC2==}[https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/using-network-security.html](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/using-network-security.html)
