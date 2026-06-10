---
category: "APP-CNF"
cvss: "N/A"
report_on_external_network_test: false
---
### Protección de Memoria de Aplicación Insuficiente
La aplicación {==APPLICATION NAME==} no proporciona suficientes protecciones de seguridad contra el almacenamiento de datos sensibles en texto claro en memoria. Un atacante con acceso al {==SERVER/WORKSTATION==} que ejecuta la aplicación podría extraer información sensible, como {==CLEAR TEXT DATABASE USER CREDENTIALS==}.
Los siguientes ejemplos muestran cómo fue posible leer {==CLEAR TEXT DATABASE USER CREDENTIALS==} en la aplicación {==APPLICATION NAME==} exportando datos de memoria mediante la herramienta "Process Hacker", con las credenciales enmascaradas donde se muestran.
{==SCREENSHOT==}
#### Impacto: Medio
Un atacante puede obtener {==CLEAR TEXT DATABASE USER CREDENTIALS==} en texto claro desde la memoria. Un atacante que extraiga estas credenciales podría potencialmente {==EXAMPLE SCENARIO - logon to the SQL server instance as the {==system administrator (sa)==} account (see section {==XREFSQL Server Login Unnecessary Privileges==) and compromise the supporting SQL database, as well as accessing any sensitive data stored within it, or any other database on the system.==}
#### Probabilidad: Bajo
Las técnicas para obtener contraseñas en texto claro desde la memoria son ampliamente conocidas y existen varias herramientas públicas para realizar estos ataques. Sin embargo, un atacante necesitaría obtener acceso físico o lógico al dispositivo donde se instala y ejecuta la aplicación para leer datos de la memoria.
#### Recomendación
Si bien no existe una solución definitiva para evitar que los atacantes accedan a datos en texto claro en memoria, se recomienda considerar poner a cero o de otro modo limpiar la memoria que contenga datos sensibles inmediatamente después de su uso y asegurarse de que otras aplicaciones no puedan acceder a la memoria. Alternativamente, considerar cifrar los datos en memoria.
