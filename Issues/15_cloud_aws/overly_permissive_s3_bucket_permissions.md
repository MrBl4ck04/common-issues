---
category: "PRV"
cvss: "5.3"
---
### Permisos Excesivamente Permisivos en Bucket S3
Varios objetos S3 tienen permisos potencialmente excesivos. Se observó que el acceso público de "lectura de objetos" se aplica a los objetos S3 de los siguientes buckets S3 públicos:

{==BULLET_POINT_S3==}

A continuación se muestra un ejemplo:

{==SCREENSHOT==}

Además, la estructura de rutas S3 de los siguientes buckets S3 es accesible de forma anónima:

{==BULLET_POINT_S3==}

A continuación se muestra un ejemplo:

{==SCREENSHOT==}
#### Impacto: Alto
Un atacante puede obtener acceso a cualquier objeto almacenado en estos buckets S3, incluida información altamente sensible como copias de seguridad de máquinas virtuales y documentos de migraciones de datos anteriores. Además, los nombres de archivo están disponibles para usuarios anónimos, lo que puede revelar información sensible como contenido del sitio web o identificadores únicos globales (GUID).
#### Probabilidad: Medio
Dado que la estructura de rutas S3 es accesible de forma anónima, sería trivial para un atacante identificar la dirección del bucket y los nombres de los objetos para acceder a ellos. Varias brechas de datos sensibles de alto perfil han ocurrido debido a esta falla de seguridad.
#### Recomendación
Se recomienda eliminar los permisos públicos de los buckets S3 para asegurarse de que la estructura de rutas S3 no esté disponible de forma anónima. Revise y aplique los permisos apropiados a todos los objetos de los buckets S3; si los objetos ya no son necesarios, elimínelos. Además, considere utilizar AWS Identity and Access Management Access Analyzer, que permite monitorear las políticas de acceso a buckets S3 y configurar alertas. Finalmente, revise las mejores prácticas de seguridad de AWS para Amazon S3:

[https://docs.aws.amazon.com/AmazonS3/latest/dev/security-best-practices.html]()
