---
category: "APP-ACC"
cvss: "N/A"
report_on_external_network_test: false
---
### Permisos de Carpeta de Aplicación Débiles
Las carpetas de la aplicación {==APPLICATION NAME==} en el {==SERVER/WORKSTATION==} analizado presentan permisos de seguridad débiles, ya que el grupo con {==low/high==} privilegios {=="Domain Users/Authenticated Users/Everyone/Linux_Group"==} tiene permisos de {==full control==} sobre las carpetas, como se muestra a continuación, lo que permite a los usuarios modificar los archivos y el contenido de las carpetas.
{==SCREENSHOT==}

El siguiente resultado detalla los permisos de la carpeta de la aplicación en {==HOSTNAME==}
> icacls "C:\PATH\TO\APPLICATION\FOLDER" {==WINDOWS==}
$ ls -lR /PATH/TO/FOLDER {==LINUX==}
{==CODIFY OUTPUT==}

Como resultado, un atacante autenticado o un usuario malicioso podría intentar reemplazar el ejecutable o uno de los archivos DLL dentro de la carpeta de la aplicación con una versión maliciosa (ver sección {==XREF DLL HIJACKING==}). También podría ser posible realizar ataques adicionales contra usuarios colocando un archivo Shell Command File (.scf) malicioso dentro de la carpeta, por ejemplo, diseñado para capturar hashes de contraseñas de Windows de usuarios del dominio cuando un usuario o servicio lo abra. {==AMEND FOR LINUX ETC==}
#### Impacto: Alto
Un atacante podría aprovechar este problema para modificar la aplicación y realizar acciones arbitrarias, como las relacionadas con la escalada de privilegios, o para realizar ataques contra otros sistemas de {==CLIENTNAME==}. Los permisos débiles también podrían aprovecharse para intentar obtener hashes de contraseñas de otros usuarios de la aplicación.
#### Probabilidad: Medio
Aunque los usuarios pertenecientes al grupo {=="Domain Users/Authenticated Users/Everyone"==} pueden explotar este problema, los ataques relacionados requerirían cierto conocimiento técnico combinado con los permisos débiles observados durante las pruebas. Un atacante también necesitaría acceso autenticado al sistema que aloja la aplicación.
#### Recomendación
Se recomienda asegurarse de que todo el software esté instalado en directorios protegidos, como "C:\Program Files" o "C:\Program Files (x86)", y que solo los usuarios administrativos tengan permisos de "crear", "modificar" o "escribir" en el directorio de instalación para evitar que un atacante modifique o reemplace los archivos de la aplicación.
