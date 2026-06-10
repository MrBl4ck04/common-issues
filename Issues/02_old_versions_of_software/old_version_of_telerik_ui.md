---
category: "UPD"
cvss: "TBC"
---
### Versión Desactualizada de Telerik UI
{Los sitios web a continuación utilizan||El sitio web en la URL utiliza} una versión antigua del framework Telerik UI, que proporciona a los desarrolladores la capacidad de crear funcionalidades de interfaz de usuario como gráficos. La versión identificada se ve afectada por una serie de vulnerabilidades que podrían derivar en ejecución remota de código sin autenticación.

{==URLs==}

{==OPTION CVE-2017-9248 or CVE-2017-11317==} Las páginas administrativas de Telerik UI están protegidas por un cifrado débil (CVE-2017-9248, CVE-2017-11317), que un atacante no autenticado puede explotar mediante brute force de una clave de cifrado válida para acceder al panel administrativo de carga de archivos. Desde allí, es posible cargar una web shell y obtener ejecución remota de código en el servidor web.

{==OPTION CVE-2019-18935==} Cuando las restricciones de acceso impiden a un atacante ejecutar código bajo el directorio raíz web, una vulnerabilidad de deserialización en Telerik UI (CVE-2019-18935) permite la ejecución de código desde cualquier directorio. Al explotar primero la vulnerabilidad anterior para cargar un archivo DLL malicioso, un atacante puede ejecutar el código contenido en él mediante una solicitud serializada diseñada que hace referencia al archivo cargado.

Como prueba de concepto, fue posible {==OPTION PoC depending on CVE==}.

Para más información sobre estas vulnerabilidades, consulte los siguientes avisos de seguridad:

[https://www.telerik.com/support/kb/aspnet-ajax/details/cryptographic-weakness]()
[https://www.telerik.com/support/kb/aspnet-ajax/upload-%27async%28/details/unrestricted-file-upload]()
[https://www.telerik.com/support/kb/aspnet-ajax/details/allows-javascriptserializer-deserialization]()
#### Impacto: Alto
Un atacante no autenticado puede{==OPTION==} realizar acciones administrativas en el servidor, como cargar archivos maliciosos. Esto permite a un atacante obtener ejecución remota de código, derivando en el compromiso total de un servidor web.
#### Probabilidad: Alto
La versión de Telerik UI puede identificarse mediante la inspección manual del código fuente HTML (ver sección {==XREF==}). Estas vulnerabilidades están bien documentadas y existen herramientas disponibles públicamente que facilitan a los atacantes la realización de los exploits.
#### Recomendación
Se recomienda actualizar la versión de Telerik UI a la última versión disponible. Consulte el siguiente enlace para más información:

[https://www.telerik.com/support/whats-new]()

Adicionalmente, se recomienda revisar las políticas y procedimientos formales para asegurar que el software sea verificado regularmente en busca de actualizaciones disponibles.
