---
category: "APP-ATH"
cvss: "6.0"
---
### Contraseñas Almacenadas como Hashes MD5
La aplicación web en {==URL==} almacena las contraseñas como hashes utilizando el algoritmo MD5. Almacenar contraseñas como hashes MD5 es considerablemente mejor que hacerlo en texto claro o mediante un algoritmo de cifrado reversible; sin embargo, con el tiempo MD5 se ha vuelto más vulnerable a ataques de fuerza bruta debido al incremento en la velocidad de procesamiento y al uso de tablas rainbow.
#### Impacto: Medio
Un atacante que tenga acceso a los hashes MD5 puede utilizar herramientas como John the Ripper o Hashcat, o herramientas en línea para descifrar los hashes. Las contraseñas en texto claro obtenidas pueden luego utilizarse para iniciar sesión en la aplicación, o en cualquier otro sistema donde se reutilicen las mismas credenciales.
#### Probabilidad: Bajo
Un atacante necesitaría obtener acceso a los hashes de contraseñas, por ejemplo, mediante {==SQL injection==} (véase la sección {==XREFSqlInjection==}).
#### Recomendación
Se recomienda almacenar los hashes de contraseñas utilizando algoritmos como bcrypt, scrypt o PBKDF2, que emplean sales únicas para cada usuario y están diseñados para resistir ataques de fuerza bruta.

{==OPTION PHP==} El siguiente artículo contiene orientación sobre cómo actualizar hashes MD5 almacenados a Bcrypt:

[https://www.michalspacek.com/upgrading-existing-password-hashes]()
