---
category: "PRC"
cvss: "N/A"
---
### Rotación Insuficiente de Claves de Acceso
La inspección manual indicó que las siguientes claves de acceso de varias cuentas de administradores y usuarios con privilegios bajos no se rotan cada 90 días o con menor frecuencia.

{==TABLE: Access Key ID|Create Date|User|Role==}

{==OPTION==} Además, se observó que varias cuentas tienen múltiples claves (véase la sección {==XREF_Multiple_Access_Keys_Assigned_to_Users==}).
#### Impacto: Medio
Un atacante que comprometa una clave de acceso podrá utilizarla para realizar actividades maliciosas de manera indefinida, o hasta que la clave sea revocada o eliminada. El nivel de acceso dependerá de los permisos otorgados a la cuenta comprometida.
#### Probabilidad: Medio
Las claves de acceso que no se rotan periódicamente tienen mayor probabilidad de ser comprometidas, por ejemplo como resultado del intercambio de claves. Sin embargo, un atacante aún necesitaría obtener acceso a las claves, por ejemplo comprometiendo un sistema donde estén almacenadas o recuperándolas de buckets S3 públicos o repositorios.
#### Recomendación
Se recomienda rotar periódicamente las claves de acceso siguiendo las mejores prácticas de AWS.

[https://docs.aws.amazon.com/accounts/latest/reference/credentials-access-keys-best-practices.html]()
[https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_access-keys.html#Using_RotateAccessKey]()
[https://aws.amazon.com/blogs/security/how-to-rotate-access-keys-for-iam-users/]()

Como alternativa, considere el uso de credenciales de seguridad temporales para reducir el riesgo en caso de que las credenciales sean expuestas accidentalmente. La siguiente página proporciona más información:

[https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_temp.html]()
