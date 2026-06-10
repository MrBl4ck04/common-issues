---
category: "UPD"
cvss: "3.7"
---
### OpenSSL: La Reanudación de Sesión Permite la Degradación del Conjunto de Cifrado
La versión de OpenSSL instalada en el sistema afectado{s||} presenta una vulnerabilidad de reanudación de sesión que podría permitir a un atacante degradar el conjunto de cifrado y utilizar cifrados más débiles o deshabilitados.

Un atacante puede degradar el conjunto de cifrado manipulando la caché de sesiones, lo que provocará que las reanudaciones posteriores de la sesión utilicen el conjunto de cifrado seleccionado por el atacante. Esto puede observarse en el siguiente ejemplo:

{==https://url==}
```
Initial Cipher : {==TLS1_CK_DHE_RSA_WITH_AES_256_CBC_SHA==}
Resumed Cipher : {==SSL3_CK_ADH_DES_192_CBC_SHA==}
```
#### Impacto: Medio
Un atacante podría forzar que las sesiones reanudadas utilicen un cifrado más débil elegido por él. Esto podría facilitarle la realización de otros ataques.
#### Probabilidad: Bajo
Un atacante necesitaría estar en la red del cliente y haber explotado previamente un ataque de envenenamiento ARP o de envenenamiento DNS.
#### Recomendación
Se recomienda verificar las versiones de todas las instalaciones de OpenSSL para asegurarse de que está instalada la última versión segura ({==version==}). Puede encontrarse información adicional en el sitio web de OpenSSL:

[https://www.openssl.org]()
