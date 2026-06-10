---
category: "NET"
cvss: "5.3"
---
### Reglas de Grupo de Seguridad de Entrada Insuficientes
La revisión de los grupos de seguridad reveló que se permite todo el tráfico entrante desde varias fuentes, sin reglas que limiten las comunicaciones de red a servicios específicos con una necesidad empresarial justificada, como se muestra en los siguientes ejemplos:

{==[SECURITY  GROUP NAME]==}
{==[SCREENSHOT]==}
#### Impacto: Medio
La ausencia de reglas de tráfico entrante rigurosas expone servicios innecesarios en instancias que podrían ser potencialmente explotados por un atacante.
#### Probabilidad: Medio
Un atacante necesitaría explotar otra vulnerabilidad en los servicios expuestos para que esto represente un problema. Los sistemas individuales pueden tener sus propios firewalls basados en host.
#### Recomendación
Se recomienda revisar los grupos de seguridad para asegurarse de que existan reglas de entrada que permitan únicamente el tipo de tráfico requerido desde direcciones IP o rangos de red específicos.

{==OPTION AZURE==} Puede encontrar más información sobre las mejores prácticas de seguridad de red en Azure en el siguiente enlace:

[https://docs.microsoft.com/en-us/azure/security/azure-security-network-security-best-practices](https://docs.microsoft.com/en-us/azure/security/azure-security-network-security-best-practices)

{==OPTION AWS==} Puede encontrar más información sobre las mejores prácticas de seguridad de red en AWS en el siguiente enlace:

[https://aws.amazon.com/whitepapers/aws-security-best-practices/](https://aws.amazon.com/whitepapers/aws-security-best-practices/)

Los grupos de seguridad de AWS también están documentados en el siguiente enlace:

{==OPTION VPC==}[https://docs.aws.amazon.com/vpc/latest/userguide/VPC_SecurityGroups.html](https://docs.aws.amazon.com/vpc/latest/userguide/VPC_SecurityGroups.html)
{==OPTION EC2==}[https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/using-network-security.html](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/using-network-security.html)
