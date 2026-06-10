---
category: "CRY"
cvss: "N/A"
---
### Almacenamiento Cifrado con Claves Administradas por la Plataforma
Varios recursos del entorno están cifrados en reposo mediante claves administradas por la plataforma (PMKs) en lugar de claves administradas por el cliente (CMKs). El uso de CMKs permite a las organizaciones tener un control más granular sobre el proceso de cifrado y descifrado de datos.

{==All Azure storage accounts, all virtual machine disks and all SQL servers were identified to be encrypted using Microsoft-managed keys.==}
#### Impacto: Medio
El uso de PMKs otorga menos control sobre las claves de cifrado y menor visibilidad sobre cómo se utilizan. Si una clave se ve comprometida, {==CLIENTNAME==} no tendría la capacidad de revocarla o rotarla. Esto aumenta el riesgo de compromiso de claves, ya que un atacante que obtenga acceso a una PMK puede descifrar todos los recursos cifrados con esa clave.
#### Probabilidad: Bajo
Un atacante necesitaría obtener acceso privilegiado a la infraestructura de Azure para explotar este problema, lo cual no es probable.
#### Recomendación
Se recomienda revisar los requisitos de protección de datos y asegurarse de que sean apropiados para la sensibilidad de los datos almacenados. Los siguientes artículos de Microsoft proporcionan más información sobre el uso de claves administradas por el cliente:

[https://learn.microsoft.com/en-us/azure/storage/common/storage-service-encryption]()
[https://learn.microsoft.com/en-us/azure/virtual-machines/disk-encryption]()
