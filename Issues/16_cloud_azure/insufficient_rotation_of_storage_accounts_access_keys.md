---
category: "CNF"
cvss: "N/A"
---
### Rotación Insuficiente de Claves de Acceso de Cuentas de Almacenamiento
El análisis automatizado de recursos de Azure indicó que las claves de acceso utilizadas para las Cuentas de Almacenamiento de Azure no se rotan periódicamente, por ejemplo, cada 90 días.
#### Impacto: Medio
Un atacante que comprometa una clave de acceso podrá utilizarla para realizar actividades maliciosas contra el almacenamiento de forma indefinida o hasta que la clave sea revocada o eliminada.
#### Probabilidad: Bajo
Las claves de acceso que no se rotan periódicamente tienen mayor probabilidad de ser comprometidas, por ejemplo, como resultado del intercambio de claves. Sin embargo, un atacante aún necesitaría obtener acceso a las claves, por ejemplo, comprometiendo un sistema donde se almacenen.
#### Recomendación
Se recomienda considerar la rotación periódica de las claves de acceso, según las mejores prácticas de Microsoft. Si se utiliza Azure Key Vault, es posible rotar las claves de acceso automáticamente, por ejemplo, cada 90 días. Según la sensibilidad de cada cuenta de almacenamiento, las claves podrían rotarse con menor frecuencia.

Si no es posible utilizar Key Vault para rotar automáticamente las claves de acceso, puede lograrse de forma programática mediante Azure PowerShell. La siguiente página muestra un ejemplo:

[https://learn.microsoft.com/en-us/azure/storage/scripts/storage-common-rotate-account-keys-powershell]()
