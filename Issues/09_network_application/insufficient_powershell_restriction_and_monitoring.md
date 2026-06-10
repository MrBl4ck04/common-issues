---
category: "CNF"
cvss: "N/A"
---
### Restricción y Monitoreo Insuficiente de PowerShell
Durante la prueba de penetración de red interna, se utilizaron varias herramientas ofensivas de PowerShell para enumerar usuarios y grupos, lanzar procesos o extraer información cargada en memoria. Sin embargo, el personal de TI de {==CLIENTNAME==} no fue notificado de estas actividades. Como resultado, el personal de TI de {==CLIENTNAME==} no podría detectar y responder oportunamente a los ataques realizados mediante herramientas de PowerShell.
#### Impacto: Medio
Un atacante puede ejecutar scripts de PowerShell para realizar actividades maliciosas, como inyectar código directamente en memoria, eludiendo muchas soluciones antivirus.
#### Probabilidad: Medio
Varias técnicas ofensivas utilizan PowerShell para realizar actividades maliciosas. Además, PowerShell está instalado por defecto desde Windows 7 y Windows Server 2008 R2. Un atacante tendría que estar autenticado en un sistema de {==CLIENTNAME==} para llevar a cabo dichos ataques.
#### Recomendación
Se recomienda instalar PowerShell v5, que proporciona mayor seguridad y registro mejorado, como "Script Block Logging" y "System-wide transcripts", y también asegurarse de que PowerShell v2 esté desinstalado donde sea posible.

Habilite el "Modo de Lenguaje Restringido" (Constrained Language Mode). Este modo solo permite la funcionalidad principal de PowerShell y evita la ejecución de las características de lenguaje extendido frecuentemente utilizadas por herramientas ofensivas de PowerShell, como llamadas a .Net y API de Windows, y acceso COM. Esto se puede lograr mediante directiva de grupo configurando la política "__PSLockdownPolicy" en "4" en la siguiente ubicación:

```
Computer Configuration\Preferences\Windows Settings\Environment\
```

Tenga en cuenta que estas configuraciones pueden impedir la ejecución de scripts legítimos de PowerShell. Por lo tanto, se deben realizar pruebas adicionales en un entorno de pruebas antes de implementarlas en todos los sistemas en producción.

Habilite el registro de PowerShell para garantizar que toda la actividad realizada a través de PowerShell quede registrada. Esto puede lograrse mediante directiva de grupo configurando la política "Activar el registro de módulos" en "*" en la siguiente ubicación:

```
Computer Configuration\Policies\Administrative Template\Windows Components\Windows PowerShell\
```

Monitoree y reenvíe los eventos de registro de PowerShell (como los IDs de evento 400 y 800) y los eventos de operación de PowerShell (como los IDs de evento 4100, 4103, 4104) a una solución de registro centralizado que verifique indicadores clave como "TOKEN_PRIVILEGES", "SE_PRIVILEGE_ENABLED" y "System.Reflection.AssemblyName".

Consulte los siguientes artículos para obtener más información:

[https://learn.microsoft.com/en-gb/archive/blogs/kfalde/pslockdownpolicy-and-powershell-constrained-language-mode]()
[https://adsecurity.org/?p=2604]()
