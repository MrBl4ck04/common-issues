---
category: "PRV"
cvss: "N/A"
---
### Cuenta Root en Uso Activo
La cuenta root genérica y privilegiada de AWS parece estar en uso activo, lo que puede dificultar el seguimiento de acciones específicas realizadas por miembros individuales del personal administrativo. El uso más reciente de la cuenta root se registró {==NUMBER==} días antes de la fecha de la auditoría técnica de seguridad de AWS, lo que sugiere que la cuenta root se utiliza de forma activa. La cuenta root tiene privilegios muy elevados y solo ciertas tareas administrativas de AWS requieren dicho acceso.
#### Impacto: Alto
Si esta cuenta es comprometida, se produciría de inmediato un compromiso total de la infraestructura de AWS de {==CLIENTNAME==}. Las acciones realizadas con esta cuenta podrían afectar la disponibilidad del servicio, así como la confidencialidad e integridad de los datos. Además, si la cuenta root compartida se utiliza con frecuencia, es muy difícil rastrear el acceso al sistema y las actividades realizadas por personas específicas.
#### Probabilidad: Bajo
Un atacante necesitaría conocer la contraseña de la cuenta root compartida, por ejemplo un empleado descontento, o haber comprometido las credenciales mediante ingeniería social. {==OPTION==} Sin embargo, la autenticación multifactor (MFA) está habilitada en esta cuenta, por lo que la contraseña root por sí sola no otorgaría acceso al entorno de AWS.
#### Recomendación
Se recomienda que todos los usuarios utilicen una cuenta individual y nominada, con permisos aplicados siguiendo el principio de mínimo privilegio.

La titularidad de la cuenta root debe dividirse entre al menos dos partes distintas, por ejemplo los desarrolladores que conocen la contraseña de la cuenta y otros que tienen en posesión la clave MFA. Esto garantiza que el uso de la cuenta root pueda ser monitoreado y facilita la aplicación de procedimientos estrictos de gestión de cambios en torno al uso de la cuenta.

La siguiente página proporciona más información sobre la gestión segura de la cuenta root de AWS:

[https://summitroute.com/blog/2018/06/20/managing_aws_root_passwords_and_mfa/]()
