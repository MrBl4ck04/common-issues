---
category: "CRY"
cvss: "4.7"
---
### Datos Sin Cifrar en Reposo
{==OPTION AWS==} La inspección de los buckets S3 reveló que el cifrado en reposo no se aplica {==OPTION==}de manera consistente. La captura de pantalla a continuación muestra un respaldo del bucket {==NAME==} que no está cifrado.

{==[SCREENSHOT OF BUCKET ENCRYPTION PROPERTIES]==}

{==OPTION AZURE==} Los volúmenes del sistema operativo de las máquinas virtuales de Azure disponibles en el grupo de recursos "{==RESOURCEGROUP==}" no están cifrados, como se muestra en la siguiente captura de pantalla:

{==[IMAGE]==}
#### Impacto: Alto
Dado que los datos no están cifrados en reposo, un atacante que obtenga acceso a un disco duro virtual podría aprovechar esta situación para acceder a la información almacenada en el disco.

{==OPTION AWS==} Los buckets que contienen información de {==CLIENTNAME==} podrían ser accesibles por un atacante que haya comprometido los servidores de AWS o que posea una clave de acceso válida (véase la sección {==XREFKeyDisclosure==}).

{==OPTION AZURE==} Un atacante que obtenga acceso a los discos duros virtuales tendría acceso sin restricciones a la información almacenada en ellos. Esto podría incluir información sensible, credenciales de inicio de sesión guardadas o contraseñas locales.
#### Probabilidad: Bajo
{==OPTION AWS==} Un atacante aún necesitaría comprometer el servidor que aloja los buckets S3 sin cifrar de {==CLIENTNAME==} u obtener acceso válido a AWS.

{==OPTION AZURE==} Un atacante tendría que acceder a la estación de trabajo de un usuario que haya descargado una copia del disco duro virtual.
#### Recomendación
{==OPTION AWS==} Se recomienda aplicar cifrado del lado del servidor en todos los buckets S3. Consulte el siguiente enlace para obtener más información:

[https://docs.aws.amazon.com/AmazonS3/latest/dev/bucket-encryption.html]()

{==OPTION AZURE==} Se recomienda habilitar e implementar Azure Disk Encryption en todos los discos duros virtuales. Además, asegúrese de contar con procedimientos seguros de gestión de claves. Azure Key Vault es una posible solución.

Puede encontrar más información en el siguiente enlace:

[https://docs.microsoft.com/en-gb/azure/security/fundamentals/azure-disk-encryption-vms-vmss]()
