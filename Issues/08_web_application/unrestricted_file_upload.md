---
category: "APP-CNF"
cvss: "9.9"
report_on_external_network_test: true
---
### Carga de Archivos Sin Restricción
El sitio web afectado contiene {==múltiples páginas||una página==} que permite a usuarios {==no autenticados==} subir archivos. Los archivos subidos no están restringidos a extensiones de tipo de archivo específicas {==OPTION==} y no se analizan en busca de contenido malicioso. Esto permitiría a un atacante subir archivos HTML o ejecutables para llevar a cabo ataques del lado del cliente, como ataques de cross-site scripting, ataques de descarga silenciosa o ataques de ingeniería social.

{==URLS==}

La tabla a continuación resume las {==extensiones/tipos de contenido==} permitidos:

{==TABLE==}

La siguiente prueba de concepto muestra {==PoC==}. El archivo subido estará disponible en el servidor web en la siguiente URL:

{==URL and screenshot==}

{==OPTION==} Nótese que las pruebas de esta funcionalidad también revelaron que los archivos subidos no son escaneados en busca de malware (véase la sección {==XREF-file-not-scanned==}).
#### Impacto: Alto
Un atacante podría intentar comprometer una cuenta de {==administrador==} mediante ataques del lado del cliente y obtener control del sitio web. {==OPTION==} Adicionalmente, un atacante podría distribuir malware, como ransomware, dentro de la red de {==CLIENTNAME==}.
#### Probabilidad: Medio
Las vulnerabilidades de carga de archivos son fallas conocidas en aplicaciones web y son explotadas regularmente por atacantes. Explotar esta vulnerabilidad es sencillo; sin embargo, requeriría un elemento de ingeniería social {==OPTION==}, y un atacante necesitaría tener una cuenta válida con el rol {==ROLE==} para explotar esta vulnerabilidad.
#### Recomendación
Se recomienda restringir la carga de archivos a una lista predefinida y aprobada de tipos de archivos, como {==PNG==}. Esto debe lograrse siguiendo un enfoque de lista de permitidos y aplicarse mediante controles del lado del servidor que verifiquen tanto la extensión del archivo como su contenido real, además de sanear los metadatos del archivo. Adicionalmente, se deben eliminar los caracteres especiales de los nombres de archivo y sus extensiones, y aplicar un límite en la longitud del nombre del archivo.

La siguiente página de OWASP proporciona más información sobre cómo prevenir la carga de archivos sin restricción.

[https://cheatsheetseries.owasp.org/cheatsheets/File_Upload_Cheat_Sheet.html]()

{==OPTION==}Adicionalmente, asegurarse de que todos los archivos subidos sean analizados en busca de contenido malicioso por un antivirus del lado del servidor antes de ser servidos a los usuarios, y que el contenido malicioso sea puesto en cuarentena adecuadamente (véase la sección XREF_file_not_scanned).
