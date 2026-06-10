---
category: CNF
cvss: N/A
---
### DynamoDB Sin Copias de Seguridad
La inspección de {==DynamoDB tables below==} reveló que no se están realizando copias de seguridad, ya sea mediante la función de recuperación a un punto en el tiempo (PITR) o mediante copias de seguridad bajo demanda.

{==XREF_BULLET_POINTS==}

A continuación se muestra un ejemplo:

{==XREF_SCREENSHOT==}
#### Impacto: Medio
La disponibilidad de los datos de DynamoDB no puede garantizarse si los datos son eliminados o modificados de forma accidental o intencional.
#### Probabilidad: Bajo
Un atacante necesitaría tener acceso privilegiado a la base de datos DynamoDB para eliminar o modificar los datos. De lo contrario, tendría que explotar otra vulnerabilidad en un servicio que interactúe con la base de datos DynamoDB.
#### Recomendación
Se recomienda configurar las copias de seguridad de DynamoDB utilizando parámetros que se alineen con las políticas actuales de retención de datos y copias de seguridad de la organización. El siguiente artículo de AWS proporciona más información:

[https://aws.amazon.com/dynamodb/backup-restore/]()
