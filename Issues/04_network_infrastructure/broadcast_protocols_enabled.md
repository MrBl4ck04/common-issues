---
category: "NET"
cvss: "9.3"
---
### Protocolos de Difusión Habilitados
Una revisión de los sistemas en alcance y el análisis del tráfico de red mostraron que NetBIOS sobre TCP/IP, Link-Local Multicast Name Resolution (LLMNR) y multicast DNS (mDNS) estaban habilitados. Estos protocolos son utilizados por sistemas Windows para enviar mensajes de difusión en la red cuando las solicitudes DNS fallan, por ejemplo, solicitudes del dominio "wpad" (Web Proxy Auto-Discovery Protocol), que se solicita de forma predeterminada cuando se abre Internet Explorer en un sistema sin el parche Microsoft MS16-077 instalado.

Como resultado, un atacante puede responder a los mensajes de difusión para capturar las respuestas de desafío NTLM, las cuales contienen los password hashes de los usuarios. Los password hashes capturados pueden ser descifrados de forma offline mediante ataques de diccionario, o utilizarse para realizar ataques de relay SMB; es decir, podrían reutilizarse para autenticarse en sistemas donde la firma SMB está deshabilitada (ver sección {==XREFtoSMBSigningDisabled==}).

La siguiente imagen muestra que los ajustes predeterminados para solicitar el dominio "wpad" estaban habilitados en el controlador de dominio {==HOSTNAME (IP ADDRESS)==}.

{==ADDSCREENSHOT==}

Además, los ajustes de NetBIOS sobre TCP/IP y LLMNR estaban habilitados, como se muestra en las imágenes a continuación:

{==ADDSCREENSHOT==}

{==OPTION==} Utilizando una herramienta conocida, Responder, fue posible capturar {NetNTLMv2 hashes||un NetNTLMv2 hash} de las siguientes {cuentas||cuenta}. Se indica que el password {hashes han||hash ha} sido enmascarado{s||} en la salida a continuación.

$ responder -I eth0
```
[...]
USERNAME IN BOLD:HOSTNAME:CHALLENGE:MASKED/TRUNCATED HASH
```

{==OPTION==} Como {estos usuarios tenían contraseñas débiles||este usuario tenía una contraseña débil} (ver sección {==XREFWeakPasswords==}), fue posible descifrar {los password hashes||el password hash} y obtener {las contraseñas||la contraseña} en texto claro.
#### Impacto: Medio
Las respuestas de desafío NTLM pueden ser capturadas por un atacante en la red interna {==DOMAIN==}. Estas respuestas contienen los password hashes de los usuarios, los cuales pueden ser descifrados de forma offline o {==OPTION==} utilizados para autenticarse contra sistemas que no exigen la firma SMB (ver sección {==XREFtoSMBSigningDisabled==}). Como resultado, un atacante puede comprometer a usuarios con contraseñas débiles, incluyendo cuentas privilegiadas, u obtener acceso al sistema operativo en un gran número de sistemas.
#### Probabilidad: Alto
Existen múltiples herramientas públicas que realizan y automatizan este ataque {==OPTION==} y no existe segregación entre las distintas subredes de la red interna de {==CLIENTNAME==} (ver sección {==XREFNetworkSegregation==}). {==OPTION==} Un gran número de cuentas privilegiadas tienen contraseñas débiles (ver sección {==XREFWeakAdministratorPasswords==}) y se ha observado que se utilizan diariamente (ver sección {==XREFInsufficientPrivilegeSeparation==}).
#### Recomendación
En la medida de lo posible, se recomienda deshabilitar los protocolos NetBIOS sobre TCP/IP, LLMNR y mDNS, y utilizar en su lugar {==solo el protocolo IPv4==} DNS. Tenga en cuenta que esto podría afectar a aplicaciones que dependen únicamente de estos protocolos. Por ejemplo, el servicio "Computer Browser" y el comando "net view" no podrán generar la lista de sistemas internos visibles. Se sugiere probar estos cambios en un entorno de pruebas antes de aplicarlos en sistemas en producción.

NetBIOS sobre TCP/IP puede deshabilitarse de varias formas:

Group Policy
```
Computer Configuration > Policies > Administrative Templates > Network > DNS Client > Configure NetBIOS settings > Disable NetBIOS name resolution
```

Graphical User Interface
```
Control Panel > Network and Internet > {Network adapter name} > Properties > Network Connections > Internet Protocol Version 4 > Properties > Advanced > WINS tab > Disable NetBIOS
```

Command line (the commands below will configure all network interfaces)
```
wmic nicconfig where TcpipNetbiosOptions=0 call SetTcpipNetbios 2
wmic nicconfig where TcpipNetbiosOptions=1 call SetTcpipNetbios 2
```

LLMNR puede deshabilitarse mediante Group Policy activando la siguiente configuración:

```
Computer Configuration > Policies > Administrative Templates > Network > DNS Client > Turn off Multicast Name Resolution
```

mDNS puede deshabilitarse mediante un objeto de Group Policy para crear una clave de registro:

```
Action: Create
Hive: HKEY_LOCAL_MACHINE
Key Path: SYSTEM\CurrentControlSet\Services\Dnscache\Parameters
Value name: EnableMDNS
Value type: REG_DWORD
Value data: 0
```

{==OPTION==} Además, se recomienda segmentar la red interna aislando las subredes según su funcionalidad y nivel de sensibilidad (ver sección {==XREF==}).
