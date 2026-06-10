---
category: "PWD"
cvss: "4"
---
### Política de Contraseñas Insuficiente
La revisión de la configuración del servicio IAM reveló una política de contraseñas débil que permite a los usuarios establecer contraseñas poco seguras, como se muestra a continuación:

{==XREF_SCREENSHOT AWS PASSWORD POLICY==}
#### Impacto: Alto
Los usuarios pueden establecer contraseñas débiles, que son más susceptibles a ataques de adivinación de contraseñas.{==OPTION==} Un atacante que comprometa una cuenta IAM podría potencialmente acceder a recursos de AWS{==, como instancias EC2 y el contenido de los buckets S3==}.
#### Probabilidad: Bajo
Un atacante necesitaría adivinar una contraseña débil.{==OPTION==} Además, la autenticación multifactor no está habilitada (véase la sección {==XREF-multi-factor-authentication-not-enforced==}).
#### Recomendación
Se recomienda implementar una política de contraseñas más robusta, especialmente para las cuentas administrativas utilizadas en portales de inicio de sesión expuestos a Internet. Para las cuentas de AWS, CIS recomienda una longitud mínima de 14 caracteres o más, y se sugiere aplicar complejidad de contraseña. Consulte la siguiente documentación de AWS para obtener más información sobre las políticas de contraseñas en AWS Identity and Access Management (IAM):

[https://docs.aws.amazon.com/securityhub/latest/userguide/iam-controls.html#iam-15]()
[https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_passwords_account-policy.html]()

El NCSC publica orientación sobre políticas de contraseñas. Consulte el siguiente enlace para obtener más información:

[https://www.ncsc.gov.uk/collection/passwords]()
