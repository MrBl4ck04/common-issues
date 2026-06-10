---
category: "MOB-CRP"
cvss: "3.8"
---
### Base de Datos SQLite3 Sin Cifrar
Se encontró que la aplicación móvil {==iOS/Android==} almacena información en el sistema de archivos local del dispositivo en {a||multiple} base{s||} de datos SQLite3,{==DBname==}, la cual {was||were} encontrada sin cifrar. Esto puede observarse en la siguiente captura de pantalla, donde la información está disponible en texto plano.

{==path\to\the\database==}
{==Screenshot==}
#### Impacto: Alto
Un atacante que obtenga acceso a {an unencrypted database||unencrypted databases} podría acceder a información sensible, como {==user IDs and access tokens==}.
#### Probabilidad: Bajo
Aunque recuperar información sensible de una base de datos SQLite3 es sencillo, un atacante primero necesitaría obtener acceso al archivo de base de datos mediante acceso físico a un dispositivo {==rooted/jailbroken==}.
#### Recomendación
Se recomienda cifrar esta y cualquier otra base de datos SQLite3 que contenga información sensible.
Una solución disponible es SQLCipher, que proporciona cifrado para archivos de bases de datos. Puede encontrarse más información en el siguiente enlace:

[https://www.zetetic.net/sqlcipher/open-source]()
