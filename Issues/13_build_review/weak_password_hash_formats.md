---
category: "PWD"
cvss: "1.9"
---
### Formatos de Hash de Contraseña Débiles
El servidor{s Linux revisado store|| stores} las contraseñas de los usuarios utilizando una serie de algoritmos de hash diferentes, algunos de los cuales son conocidos por ser débiles.

Aunque las contraseñas de algunos usuarios se almacenan utilizando el algoritmo más seguro {==SHA-512 crypt==}, otras cuentas utilizan el algoritmo heredado {==DES crypt==}, que es criptográficamente débil. Las cuentas afectadas se listan a continuación:

{==ACCOUNTLIST==}
#### Impacto: Medio
Un atacante que obtenga estos hashes de contraseñas podría descifrarlos mediante un ataque de diccionario o de fuerza bruta y obtener las contraseñas en texto claro de los usuarios. Esto podría permitirle autenticarse en otros sistemas si la contraseña es reutilizada.
#### Probabilidad: Bajo
Un atacante necesitaría comprometer completamente uno de los servidores u obtener los hashes a través de otro vector de ataque, como una copia de seguridad del sistema. Además, los usuarios tendrían que haber elegido contraseñas relativamente débiles para que pudieran ser descifradas en un tiempo razonable.
#### Recomendación
Se recomienda configurar el servidor{s||} para utilizar SHA-512 crypt al almacenar contraseñas. Tenga en cuenta que los hashes de contraseñas antiguos se conservarán hasta que los usuarios cambien sus contraseñas. {==OPTION_REDHAT==} Esto puede realizarse con el siguiente comando:

```
authconfig --passalgo=sha512 --update
```

{==OPTION_DEBIAN==} Establecer la siguiente opción en /etc/login.defs:

```
ENCRYPT_METHOD SHA512
```
