---
category: "PRV"
cvss: "N/A"
---
### Clave de Acceso API de Usuario Nunca Utilizada
La inspección manual reveló que la clave de acceso API {==KEY==} del usuario {==USER==} nunca ha sido utilizada, lo que puede indicar que no se ha realizado ninguna revisión de control de acceso de usuarios desde {==DATE==}.
#### Impacto: Medio
Si las claves de acceso no son rotadas (véase la sección {==XREF_INSUFFICIENT_ROTATION_ACCESS_KEY==}), revocadas o eliminadas cuando ya no son necesarias, un atacante que obtenga acceso a la clave y al secreto podría comprometer los servicios de AWS dependiendo del acceso que tengan las claves API, como instancias EC2 y buckets S3.
#### Probabilidad: Bajo
Un atacante necesitaría obtener acceso a la clave de acceso y al secreto del usuario para explotar este problema.
#### Recomendación
Se recomienda revisar los procedimientos de gestión de cuentas de usuario para asegurarse de que, si los usuarios ya no requieren acceso por API, sus claves sean revocadas o eliminadas. Para obtener más información, consulte las mejores prácticas de AWS para la gestión de claves de acceso:

[https://docs.aws.amazon.com/general/latest/gr/aws-access-keys-best-practices.html]()
