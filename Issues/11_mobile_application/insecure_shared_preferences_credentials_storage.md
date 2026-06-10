---
category: "MOB-DST"
cvss: "2.9"
---
### Almacenamiento Inseguro de Credenciales en Preferencias Compartidas
Se encontró que la{||s} aplicación{||es} Android almacena{||n} información sensible de forma insegura en la carpeta de preferencias compartidas del dispositivo. Información como {==nombre de usuario y contraseña==} se almacena en texto claro en el archivo {==FILE PATH==}, como se muestra a continuación:

{==PoC==}
#### Impacto: Medio
{==OPTION: considerar modificar el impacto dependiendo de la sensibilidad de la aplicación==}
Un atacante puede extraer información sensible del dispositivo {==y secuestrar cuentas de usuario==}.
#### Probabilidad: Bajo
Se necesita acceso privilegiado en el dispositivo para acceder a este archivo {==(ver sección XREF_no_root)==}. Además, un atacante tendría que estar muy motivado para atacar a los usuarios de la aplicación con esta vulnerabilidad.
#### Recomendación
Se recomienda evitar almacenar credenciales localmente. Si esto no es posible, considerar almacenarlas de forma segura en una base de datos SQLite cifrada. Una solución disponible es SQLCipher, que proporciona cifrado para archivos de base de datos. Puede encontrarse más información en los siguientes enlaces:

[https://www.zetetic.net/sqlcipher]()
[https://www.zetetic.net/sqlcipher/open-source]()

Alternativamente, si las contraseñas deben almacenarse en el archivo de preferencias compartidas, se recomienda cifrarlas con una clave y descifrarlas cuando sea necesario en tiempo de ejecución. Cabe señalar que si la clave se almacenara en el código fuente, un atacante podría recuperarla descompilando el APK. Para almacenar las claves de forma segura, se recomienda utilizar el sistema Android Keystore introducido en el nivel de API 18 de Android:

[https://developer.android.com/training/articles/keystore.html]()
