---
category: "APP-INJ"
cvss: "10.0"
report_on_external_network_test: true
---
### Inyección SQL
Varias páginas web del sitio afectado son vulnerables a SQL injection, las cuales se listan a continuación. Esta vulnerabilidad permite a un atacante {==anónimo==} inyectar código malicioso en los parámetros del sitio web, el cual será ejecutado como parte de consultas SQL en el servidor. Esto puede explotarse para acceder y leer información sensible almacenada en la base de datos {==SQL Server/Oracle/MySQL==}, incluyendo {==datos personales de los usuarios del sitio web==}.

{==OPTION==} El sitio web también utiliza el login {=="root" de MySQL/"sa" de SQL Server==} para conectarse a la base de datos. Nótese que podrían existir otras páginas vulnerables que no están listadas a continuación.

Página
Campos
{==RELATIVEURL==}
{==LISTOFFIELDS==}

{==PROOF OF CONCEPT - Explain why and what payload you used==}
#### Impacto: Alto
Un atacante podría obtener acceso a {==SENSITIVEDATA such as...==}. {==OPTION==} Esta información puede utilizarse para spam o robo de identidad.

Dado que el sitio web utiliza el login {=="root" de MySQL/"sa" de SQL Server==} para conectarse a la base de datos, un atacante podría ser capaz de escribir archivos de script en el servidor web y así obtener acceso al sistema operativo.

{==OPTION==} Un atacante podría modificar el contenido del sitio web e insertar JavaScript malicioso para intentar explotar los navegadores de los visitantes y comprometer sus sistemas.
#### Probabilidad: Alto
La inyección SQL es una vulnerabilidad bien conocida y algunas de las páginas vulnerables son accesibles públicamente y sencillas de explotar. Existe una gran cantidad de herramientas automatizadas para explotar SQL injection.
#### Recomendación
Se recomienda revisar todo el código utilizado por el sitio web y usar sentencias preparadas siempre que sea posible para todas las llamadas SQL. Si esto no es posible, como mínimo asegurarse de que todas las sentencias SQL escapen las comillas simples en todas las cadenas de texto, o utilicen conversión de tipos de datos para todos los demás tipos.

{==OPTION==} El sitio web no debe utilizar {=="root"/"sa"==}, sino un usuario con menores privilegios para acceder a la base de datos. Este usuario debe tener únicamente los privilegios mínimos necesarios para acceder a los datos. {==OPTION==} Considerar el uso de logins de base de datos separados para las áreas pública y privada con diferentes privilegios.

Véase el siguiente artículo de OWASP para más información:

[https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html]()

{==OPTION==} Véase la siguiente URL para ejemplos de código sobre el uso de sentencias preparadas (parametrizadas) en PHP:

[https://php.net/pdo.prepared-statements]()

{==OPTION==} Véase el siguiente artículo de Microsoft para más información sobre cómo prevenir la inyección SQL en Transact SQL:

[https://docs.microsoft.com/en-us/sql/relational-databases/security/sql-injection?view=sql-server-ver15]()
