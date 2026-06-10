---
category: "PRV"
cvss: "6.3"
---
### Sin Control de Acceso Basado en Roles en Cuentas de Almacenamiento de Azure
Una revisión de las cuentas de almacenamiento de Azure reveló que el Control de Acceso Basado en Roles (RBAC) no estaba configurado. Por lo tanto, cualquier usuario o sistema con acceso a la cuenta de almacenamiento tiene control total sobre toda la información almacenada en ellas. Se identificaron {las siguientes cuentas de almacenamiento||la cuenta de almacenamiento XREF_NAME} sin RBAC{:||.}

{==ACCOUNTS==}

{==OPTION==} Tenga en cuenta que estas parecen ser cuentas de almacenamiento clásicas (ver sección {==XREF_ClassicAcc==}), en lugar de las cuentas de almacenamiento de Azure Resource Manager más recientes, y que RBAC no está disponible en cuentas clásicas. Tenga en cuenta también que otras características de seguridad como el Cifrado del Servicio de Almacenamiento (SSE) tampoco están disponibles en cuentas de almacenamiento clásicas (ver sección {==XREFNoStorageServiceEncryption==}).
#### Impacto: Medio
Un atacante que comprometa un sistema que utilice {una de||} las cuenta{s||} de almacenamiento obtendrá control total sobre todos los datos en dicha cuenta, lo que podría permitirle comprometer otros sistemas que también dependan de esa cuenta de almacenamiento.
#### Probabilidad: Bajo
Un atacante necesitaría comprometer un sistema o usuario con acceso a {una de||} las cuenta{s||} de almacenamiento para explotar este problema.
#### Recomendación
Se recomienda considerar migrar los datos de las cuentas de almacenamiento clásicas a cuentas de almacenamiento de Azure Resource Manager, lo que permitiría utilizar RBAC para configurar acceso granular en las cuentas de usuario. Este acceso debe otorgarse basándose en el principio de privilegio mínimo, con cuentas que solo tengan el nivel mínimo de acceso requerido para su función. El siguiente artículo de Microsoft contiene más información sobre RBAC:

[https://docs.microsoft.com/en-gb/azure/storage/blobs/security-recommendations]()
