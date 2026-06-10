---
category: "CNF"
cvss: "TBC"
---
### Configuración de Seguridad de Bucket S3 Podría Ser Más Robusta
La configuración de seguridad de los buckets S3 indicados a continuación podría ser más robusta, ya que algunos de ellos no {==have access logging enabled, require secure transport (HTTPS) for data in transit, support versioning, enforce MFA delete of objects, enable server-side encryption and enabled public access==}.

| Nombre | Registro | Transporte Seguro | Versionado | Eliminación con MFA | Cifrado | Acceso Público |
| {==NAME==} | Habilitado | Deshabilitado | Habilitado | Deshabilitado | Habilitado | Habilitado |
| {==NAME==} | Habilitado | Deshabilitado | Habilitado | Deshabilitado | Habilitado | Habilitado |

{==OPTION==} Además, el registro de datos de CloudTrail no está configurado para S3, lo que significa que las acciones a nivel de objeto, como la descarga de un archivo, realizadas en los buckets S3 no están siendo registradas.
#### Impacto: Medio
La configuración de seguridad actual puede resultar en que los datos sean almacenados o transmitidos de forma inadecuada sin cifrado, o en capacidades insuficientes de restauración de datos y registro de auditoría en caso de un compromiso. Esto podría ocasionar la pérdida o exposición de los datos almacenados en los buckets S3.
#### Probabilidad: Bajo
Para explotar este problema, un atacante necesitaría explotar otra vulnerabilidad, por ejemplo habiendo comprometido un sistema utilizado para acceder a buckets sin cifrado.
#### Recomendación
Se recomienda revisar la configuración de seguridad de todos los buckets S3 y asegurarse de que sea adecuada para la sensibilidad de los datos almacenados. Consulte la siguiente documentación de AWS para obtener más información:

[https://docs.aws.amazon.com/AmazonS3/latest/dev/security.html]()

{==OPTION==} Considere configurar el registro de datos de CloudTrail para S3. Consulte la siguiente documentación de AWS para obtener más información:

[https://docs.aws.amazon.com/awscloudtrail/latest/userguide/logging-management-and-data-events-with-cloudtrail.html?icmpid=docs_cloudtrail_console#logging-data-events]()
