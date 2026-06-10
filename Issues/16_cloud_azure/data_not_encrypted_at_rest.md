---
category: "CRY"
cvss: "4.7"
---
### Datos No Cifrados en Reposo
El volumen del sistema operativo de la máquina virtual Azure "{==NAME(s)==}" disponible en el grupo de recursos "{==NAME(s)==}" no está cifrado, como se muestra en la siguiente captura de pantalla:

{==XREF_SCREENSHOT==}
#### Impacto: Medio
Un atacante que obtenga acceso a un disco duro virtual podría aprovechar esta situación para acceder a los datos almacenados en él. Esto podría resultar en acceso sin restricciones a información sensible, credenciales de acceso guardadas o contraseñas locales.
#### Probabilidad: Bajo
Un atacante tendría que obtener acceso a la estación de trabajo de un usuario que haya descargado una copia del disco duro virtual.
#### Recomendación
Se recomienda habilitar y desplegar Azure Disk Encryption en todos los discos duros virtuales. Adicionalmente, asegurarse de que existan procedimientos de gestión de claves seguras. Azure Key Vault es una posible solución. Más información puede encontrarse en la siguiente URL:

[https://docs.microsoft.com/en-us/azure/security/fundamentals/azure-disk-encryption-vms-vmss]()
