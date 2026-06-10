---
category: "CNF"
cvss: "3.1"
---
### Transferencia Segura de Almacenamiento No Habilitada
Las siguientes cuenta{s||} de almacenamiento no tenían habilitada la opción "Se requiere transferencia segura". Esto permite solicitudes a las cuentas desde conexiones inseguras (por ejemplo, HTTP en lugar de HTTPS).

{==ACCOUNT_LIST==}
#### Impacto: Medio
Un atacante podría interceptar información sensible transmitida por la{s||} cuenta{s||} de almacenamiento en la red.
#### Probabilidad: Bajo
Para interceptar información sensible de una cuenta de almacenamiento, un atacante en otro host necesitaría utilizar un ataque como el envenenamiento ARP.
#### Recomendación
Se recomienda considerar habilitar la opción "Se requiere transferencia segura" en los activos críticos de Azure. Más detalles sobre cómo habilitar esta opción pueden encontrarse en la siguiente URL:

[https://docs.microsoft.com/en-us/azure/storage/common/storage-require-secure-transfer]()
