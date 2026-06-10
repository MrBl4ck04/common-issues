---
category: "PRC"
cvss: "N/A"
report_on_external_network_test: false
---
### Aplicación Vulnerable a DLL Hijacking
La inspección de la aplicación {==APPLICATION NAME==} determinó que, si bien varios archivos de biblioteca de vínculos dinámicos (DLL) se cargan durante el inicio de la aplicación, algunos de estos archivos parecen estar ausentes y pueden listarse aplicando los siguientes filtros en Process Monitor:

1. El nombre del proceso es igual a {==application.exe==}
2. La ruta termina en .dll
3. El resultado contiene NOT FOUND

Una vez aplicados los filtros, Process Monitor muestra que no se pueden encontrar varios archivos, como se muestra a continuación. Una lista completa de archivos puede encontrarse en {==Appendix D==}.
{==SCREENSHOT==}

Cuando una aplicación no puede encontrar un DLL, o uno se carga sin especificar una ruta de nombre completa, Windows intenta localizar el DLL buscando en un conjunto bien definido de directorios en un orden específico. Si un atacante obtiene control de uno de los directorios en la ruta de búsqueda de DLL, puede colocar una copia del DLL en ese directorio diseñada para realizar acciones maliciosas o intentar una escalada de privilegios si la aplicación se ejecuta con privilegios de administrador.

{==OPTION==} Tenga en cuenta que, aunque Windows aplica el "modo de búsqueda segura de DLL" por defecto, fue posible deshabilitarlo durante las pruebas, como se discute en la sección {==XREF DLL Safe Search Mode can be Disabled==}. Esto se muestra en la prueba de concepto a continuación:

{==POC==}
#### Impacto: Alto
Un atacante podría aprovechar los archivos faltantes para lanzar un DLL malicioso bajo el contexto de la aplicación y realizar diversas acciones o comandos arbitrarios para lograr, por ejemplo, una presencia persistente en el sistema. {==Note that as the application was seen to be running with administrative privileges (see section XREF_Admin_privs), it is possible to escalate the privileges of the user, as showing in the proof of concept above==}
#### Probabilidad: Bajo
Un atacante necesitaría tener conocimiento de la aplicación, así como acceso local al sistema en el que se ejecuta. Para explotar esto con éxito, un atacante requeriría permisos de escritura en un directorio desde el cual el sistema pueda intentar cargar los DLLs faltantes.
#### Recomendación
{==.NET==}Se recomienda asegurarse de que se especifiquen rutas completas a los archivos DLL donde sea posible al usar las funciones LoadLibrary, LoadLibraryEx, CreateProcess o ShellExecute, y que el "modo de búsqueda segura de DLL" esté habilitado y aplicado.

Más información sobre las protecciones adicionales de DLL puede encontrarse en la siguiente URL:
[https://learn.microsoft.com/en-us/windows/win32/dlls/dynamic-link-library-security]()
