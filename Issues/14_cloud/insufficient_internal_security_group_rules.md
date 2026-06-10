---
category: "CNF"
cvss: "3.7"
---
### Reglas de Grupo de Seguridad Internas Insuficientes
No se configuraron grupos de seguridad de red en la subred "{==SUBNET_NAME==}" ({==IP_RANGE==}), como se muestra en la siguiente captura de pantalla.

{==[IMAGE]==}
#### Impacto: Medio
Un atacante que comprometa un host en la red puede conectarse directamente a estos servicios de backend para intentar acceder a datos o explotar vulnerabilidades existentes.
#### Probabilidad: Bajo
El tráfico sin restricciones facilitaría que un atacante se mueva lateralmente dentro de la infraestructura de {==CLIENT==}; sin embargo, el atacante primero necesitaría explotar otra vulnerabilidad para aprovechar este problema, o tener acceso previo a la red alojada.
#### Recomendación
Se recomienda revisar los grupos de seguridad para asegurarse de que existan reglas de entrada que permitan únicamente el tipo de tráfico requerido desde direcciones IP o rangos de red específicos.

Implemente segregación entre las distintas subredes, permitiendo el acceso entre ellas únicamente cuando sea estrictamente necesario. {==OPTION AZURE==} Puede encontrar más información sobre las mejores prácticas de seguridad de red en Azure en el siguiente enlace:

[https://docs.microsoft.com/en-us/azure/security/azure-security-network-security-best-practices](https://docs.microsoft.com/en-us/azure/security/azure-security-network-security-best-practices)

{==OPTION AWS==} Puede encontrar más información sobre las mejores prácticas de seguridad de red en AWS en el siguiente enlace:

[https://aws.amazon.com/whitepapers/aws-security-best-practices/](https://aws.amazon.com/whitepapers/aws-security-best-practices/)

Los grupos de seguridad de AWS también están documentados en el siguiente enlace:

{==OPTION VPC==}[https://docs.aws.amazon.com/vpc/latest/userguide/VPC_SecurityGroups.html](https://docs.aws.amazon.com/vpc/latest/userguide/VPC_SecurityGroups.html)
{==OPTION EC2==}[https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/using-network-security.html](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/using-network-security.html)
