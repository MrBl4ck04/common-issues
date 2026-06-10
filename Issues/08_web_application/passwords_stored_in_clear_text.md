---
category: "APP-ATH"
cvss: "6.0"
---
### Contraseñas Almacenadas en Texto Claro
Las contraseñas de los usuarios se almacenan en texto claro en la base de datos {==SQL Server==} en la tabla {==TABLENAME==} del sistema afectado.
#### Impacto: Alto
Un atacante que obtenga acceso a estos datos, por ejemplo mediante SQL injection (véase la sección {==XREF==}), podrá iniciar sesión como cualquiera de estos usuarios. Los usuarios también podrían estar reutilizando estas contraseñas en otros sistemas.
#### Probabilidad: Bajo
Un atacante solo podrá acceder a estos datos explotando otra debilidad presente en el sistema.
#### Recomendación
Se recomienda almacenar hashes con sal de las contraseñas en la base de datos utilizando un algoritmo de hashing probado y confiable, como bcrypt, scrypt o PBKDF2. La sal debe ser única para cada usuario.
