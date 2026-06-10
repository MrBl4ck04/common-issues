---
category: "APP-ACC"
cvss: "7.5"
---
### Control de Acceso Insuficiente en Archivos Estáticos
El sitio web almacena una serie de archivos estáticos en el directorio "{==assets==}" del servidor web. Estos archivos incluyen contenido cargado, como:

{==BULLETS==}

No se aplica ningún control de acceso en el directorio "{==assets==}" ni en sus subdirectorios, por lo que todos los archivos están disponibles para cualquier persona con acceso a nivel de red al sitio web, siempre que conozca una URL válida. {==OPTION==} Se observó que la mayoría de los archivos utilizan GUIDs en los nombres de archivo, {==OR==} Se observó que los archivos tienen nombres de archivo predecibles, como se muestra en el siguiente ejemplo:

{==URL==}
{==SCREENSHOT==}

{==OPTION==} Durante las pruebas, ninguno de los contenidos disponibles fue considerado excesivamente sensible, aunque las conversaciones con el personal de desarrollo indicaron que esto probablemente no sería el caso en producción.
#### Impacto: Alto
Un atacante podría obtener acceso a información potencialmente sensible almacenada en archivos estáticos dentro del directorio "{==assets==}". Esto podría resultar en la exposición de datos confidenciales.
#### Probabilidad: Bajo
Este problema es fácilmente explotable con un navegador web estándar; sin embargo, un atacante necesitaría conocer las URLs válidas para acceder a archivos específicos. {==OPTION==} Dado que el servidor web permite el listado de directorios (véase la sección {==XREFDirectoryListing==}), descubrir los nombres de archivos sería trivial. {==OPTION==} El uso de GUIDs en los nombres de archivo hace que adivinar un nombre de archivo válido sea extremadamente improbable.
#### Recomendación
Se recomienda almacenar los archivos estáticos fuera del directorio raíz del servidor web y aplicar controles de acceso mediante un manejador de descarga de archivos. Donde sea posible, se debe implementar el manejador de descarga de archivos utilizando funcionalidades bien probadas del framework, ya que existen varias vulnerabilidades comunes asociadas con los manejadores de descarga de archivos personalizados. La siguiente guía de OWASP contiene más información sobre las posibles vulnerabilidades en los manejadores de descarga de archivos:

[https://www.owasp.org/index.php/Unrestricted_File_Upload]()
