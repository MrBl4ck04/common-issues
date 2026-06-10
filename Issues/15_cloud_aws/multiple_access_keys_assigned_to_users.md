---
category: "PRV"
cvss: "N/A"
---
### Múltiples Claves de Acceso Asignadas a Usuarios
La revisión del servicio AWS IAM reveló que se asignaron múltiples claves de acceso a usuarios individuales.{==OPTION==} {==NUMBER==} de estos usuarios tienen privilegios de administrador y {==NUMBER==} claves de acceso nunca fueron utilizadas (véase la sección XREF_USER_API_ACCESS_KEY_NEVER_USED), marcadas en gris en la tabla a continuación:

{==TABLE: User|Access Key ID|Password and Access Key Enabled|Administrator Privileges==}
#### Impacto: Medio
Un atacante que comprometa una clave de acceso podría realizar acciones maliciosas, aunque el nivel de acceso dependería de los permisos otorgados a la cuenta comprometida.
#### Probabilidad: Medio
El uso de un gran número de claves de acceso innecesarias incrementa la sobrecarga de gestión y las posibilidades de ser comprometidas. Además, las claves de acceso con privilegios excesivos tienen mayor probabilidad de ser asignadas incorrectamente. Sin embargo, un atacante aún necesitaría obtener acceso a un sistema o recurso donde estén almacenadas las claves de acceso.
#### Recomendación
Se recomienda revisar las claves de acceso actuales asignadas a los usuarios para determinar si son necesarias. Asegúrese de que las políticas y procedimientos incluyan revisiones periódicas de las cuentas y las claves de acceso asociadas. Finalmente, realice una evaluación de riesgos para evaluar la necesidad de tener múltiples claves de acceso y la necesidad de tener autenticación basada en contraseña y en clave para la misma cuenta, de acuerdo con las mejores prácticas de seguridad de AWS:

[https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html#remove-credentials]()

{==OPTION==} Además, asegúrese de que MFA esté habilitado (véase la sección XREF_MFA_NOT_ENABLED) y de que las claves sin uso sean eliminadas (véase la sección XREF_USER_API_ACCESS_KEY_NEVER_USED).
