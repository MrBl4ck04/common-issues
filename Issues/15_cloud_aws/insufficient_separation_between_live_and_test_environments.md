---
category: "NET"
cvss: "4.2"
---
### Separación Insuficiente entre Entornos de Producción y Prueba
Tanto el entorno de producción como el de prueba coexisten en la misma infraestructura de cuenta. El entorno AWS de {==CLIENTNAME==} contiene datos y recursos para {==live, testing, UAT and training==} bajo la misma cuenta de AWS {==AWS_ACCOUNT_NAME==}. A continuación se muestra un ejemplo:

{==SCREENSHOT==}
#### Impacto: Alto
Un atacante que comprometa una cuenta de AWS configurada para acceder o administrar {==testing, UAT and training data==}, como una clave de acceso API perteneciente al entorno de {==testing, UAT and training==}, podría acceder al contenido del entorno de producción. Además, un usuario legítimo con acceso al entorno de {==testing, UAT and training==} podría realizar cambios no intencionales en el entorno de producción.
#### Probabilidad: Bajo
Los datos y recursos de {==Testing, training, UAT==} suelen estar menos reforzados y ser menos seguros en comparación con los entornos de producción. Sin embargo, un atacante necesitaría identificar y explotar una vulnerabilidad en uno de los recursos de AWS para aprovechar este problema.
#### Recomendación
Se recomienda utilizar múltiples cuentas de AWS para aislar los recursos y datos de producción del entorno de {==testing, UAT and training==}. Consulte el siguiente recurso de AWS para obtener más información:

[https://d0.awsstatic.com/aws-answers/AWS_Multi_Account_Security_Strategy.pdf]()
