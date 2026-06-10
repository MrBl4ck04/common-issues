---
category: "CRY"
cvss: "2.3"
---
### Cuentas de Almacenamiento de Azure Sin Cifrar
Una revisión de las cuentas de almacenamiento de Azure reveló que las siguientes cuentas no utilizan el Cifrado del Servicio de Almacenamiento (SSE), que proporciona cifrado de la información almacenada en ellas:

{==ACCOUNT_LIST==}

{==OPTION==}Tenga en cuenta que estas parecen ser cuentas de almacenamiento clásicas, en lugar de las cuentas de almacenamiento de Azure Resource Manager más recientes, y que SSE no está disponible en cuentas clásicas. {==OPTION==}Tenga en cuenta también que otras características de seguridad como el Control de Acceso Basado en Roles (RBAC) tampoco están disponibles en cuentas de almacenamiento clásicas (ver sección {==XREF_Classic_Storage_Account==}).
#### Impacto: Medio
Cualquier información almacenada en estas cuentas se encuentra sin cifrar, lo que podría permitir a alguien con acceso a la infraestructura subyacente de Azure acceder a ella. Además, esto podría afectar el cumplimiento de {==CLIENTNAME==} con los estándares de protección de datos.
#### Probabilidad: Bajo
Un atacante necesitaría obtener acceso privilegiado a la infraestructura de Azure para explotar este problema.
#### Recomendación
{==OPTION Classic Storage==}Se recomienda considerar migrar los datos de las cuentas de almacenamiento clásicas a cuentas de almacenamiento de Azure Resource Manager y configurar SSE para cifrar la información (ver sección {==XREF_Classic_Storage_Account==}). El siguiente artículo de Microsoft contiene más información:

[https://docs.microsoft.com/en-us/azure/storage/common/storage-service-encryption]()

{==OPTION Misconfiguration==}Revisar los requisitos de protección de datos y eliminación segura, e identificar si algún dato o sistema requiere protección adicional antes de migrarlo a Azure. Habilitar SSE en las cuentas de almacenamiento que se utilizarán para almacenar datos sensibles que hayan sido identificados como que requieren protección adicional. Para más información, consulte el siguiente artículo de Microsoft:

[https://azure.microsoft.com/en-gb/documentation/articles/storage-service-encryption]()
