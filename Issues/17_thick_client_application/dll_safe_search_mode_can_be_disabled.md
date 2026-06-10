---
category: "APP-ACC"
cvss: "N/A"
report_on_external_network_test: false
---
### El Modo de Búsqueda Segura de DLL Puede Deshabilitarse
Una revisión de la {==workstation==} que aloja la aplicación de cliente pesado analizada indicó que el modo de búsqueda segura de DLL puede deshabilitarse. Los archivos de Biblioteca de Vínculos Dinámicos (DLL) contienen código ejecutable que pueden utilizar las aplicaciones, y es común que existan varias versiones del mismo archivo DLL en diferentes ubicaciones dentro del sistema de archivos del sistema operativo (SO). La ubicación específica del archivo que debe utilizar la aplicación puede especificarse proporcionando la ruta completa; aunque si no se utiliza ese método, el sistema busca el DLL en varias ubicaciones designadas al momento de la carga.

El orden de búsqueda depende de si la aplicación está empaquetada (usando MSIX) o no, aunque el orden de búsqueda para una aplicación no empaquetada, con el modo de búsqueda segura de DLL habilitado, es el siguiente:

1. Redirección de DLL
2. Conjuntos de API
3. Redirección de manifiesto SxS
4. Lista de módulos cargados
5. DLLs conocidos
6. El gráfico de dependencias del paquete del proceso. (Windows 11 versión 21H2, Windows 10.0, compilación 22000 y posteriores)
7. La carpeta desde la que se cargó la aplicación
8. La carpeta del sistema
9. La carpeta del sistema de 16 bits
10. La carpeta de Windows
11. La carpeta actual
12. Los directorios listados en la variable de entorno PATH

Sin embargo, durante las pruebas fue posible deshabilitar el modo de búsqueda segura de DLL modificando la siguiente clave de registro DWORD y estableciendo su valor en cero:

```
{==HKEY_LOCAL_MACHINE\System\CurrentControlSet\Control\Session Manager\SafeDllSearchMode==}
```

Una vez deshabilitado, el orden de búsqueda cambia de modo que "la carpeta actual" se mueve de la posición 11 a la posición 8 en la secuencia, inmediatamente después del paso 7, lo que hace que la aplicación sea más susceptible a ataques de DLL hijacking {==XREF_DLL_HIJACKING==}.

Más información sobre el orden de búsqueda de DLL puede encontrarse en la siguiente URL:

[https://learn.microsoft.com/en-us/windows/win32/dlls/dynamic-link-library-search-order]()
#### Impacto: Medio
Un atacante o usuario malicioso que pueda deshabilitar el modo de búsqueda segura de DLL podría forzar a la aplicación a ejecutar un archivo DLL personalizado desde la carpeta actual, lo que llevaría al compromiso del sistema.
#### Probabilidad: Bajo
La aplicación necesitaría ser vulnerable a DLL hijacking, como se discute en la sección {==XREF DLL HiJacking}.
#### Recomendación
Se recomienda considerar aplicar el modo de búsqueda segura de DLL mediante Directiva de Grupo a través de la configuración del registro que se muestra a continuación y asegurarse de que los permisos adecuados de registro estén aplicados para evitar que usuarios con bajos privilegios creen o modifiquen valores del registro y deshabiliten el modo de búsqueda segura de DLL.

```
Action: Update
Hive: HKEY_LOCAL_MACHINE
Key Path: SYSTEM\CurrentControlSet\Control\Session Manager
Value name: SafeDllSearchMode
Value type: REG_DWORD
Value data: 1
Base: Decimal
```
