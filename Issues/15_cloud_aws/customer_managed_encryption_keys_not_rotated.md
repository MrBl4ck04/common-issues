---
category: TBA
cvss: N/A
---
### Claves de Cifrado Administradas por el Cliente No Rotadas
La inspección de las claves administradas por el cliente mostró que las claves no están siendo rotadas automáticamente. Las claves identificadas se listan a continuación:

{==XREF_TABLE: Alias|ID==}

A continuación se muestra un ejemplo:

{==XREF_SCREENSHOT==}
#### Impacto: Medio
Un atacante que comprometa una clave de cifrado podrá utilizarla para descifrar datos potencialmente sensibles de manera indefinida, o hasta que la clave sea revocada o eliminada. El nivel de sensibilidad de los datos dependerá del tipo de datos que la clave esté cifrando.
#### Probabilidad: Bajo
Las claves de cifrado que no se rotan periódicamente tienen mayor probabilidad de ser comprometidas. Sin embargo, un atacante aún necesitaría obtener acceso a las claves, por ejemplo comprometiendo un sistema donde estas estén almacenadas.
#### Recomendación
Se recomienda asegurarse de que las claves administradas por el cliente se roten automáticamente de forma anual. En función de la sensibilidad de los datos protegidos con cifrado, considere rotar las claves manualmente cada 90 días utilizando alias. Las siguientes páginas de AWS proporcionan más información:

[https://docs.aws.amazon.com/kms/latest/developerguide/rotate-keys.html]()
[https://aws.amazon.com/premiumsupport/knowledge-center/rotate-keys-customer-managed-kms/]()
