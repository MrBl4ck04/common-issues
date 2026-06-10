---
category: "NET"
cvss: "4.3"
---
### Restricciones de Red Insuficientes en el Controlador Inalámbrico
El escaneo de red desde los siguientes SSIDs inalámbricos reveló que no existe restricción para acceder al inicio de sesión de administración de los Controladores de Red de Área Local Inalámbrica (WLC).

```
{==SSID_LIST_OR_TABLE==}
```

Consulte la tabla a continuación, que muestra qué SSIDs inalámbricos permiten acceso a las interfaces WLC:

{==TABLE==}

{==OPTION==} Cabe señalar que la red inalámbrica "{==SSID==}" es una red inalámbrica abierta que no requiere autenticación. Como resultado, cualquier persona puede conectarse a ella e iniciar ataques contra el Controlador de Red de Área Local Inalámbrica.
#### Impacto: Medio
Los usuarios anónimos pueden alcanzar los Controladores de Red de Área Local Inalámbrica en la red de {==CLIENTNAME==}. Esto les permitiría ejecutar ataques contra estos controladores, incluyendo ataques de fuerza bruta contra el portal web o el servicio SSH. Si un atacante compromete un controlador, podría modificar las configuraciones de red para redirigir su tráfico hacia la red interna de {==CLIENTNAME==}.
#### Probabilidad: Medio
Un atacante necesitaría comprometer un Controlador de Red de Área Local Inalámbrica para obtener acceso a la red interna, lo cual requeriría la existencia de otra vulnerabilidad, como una contraseña débil o una vulnerabilidad en el dispositivo.
#### Recomendación
Se recomienda prevenir el acceso a los Controladores de Red de Área Local Inalámbrica desde clientes conectados a cualquier red inalámbrica. Utilizar configuraciones de VLAN, enrutamiento y firewall para habilitar flujos de tráfico estrictamente controlados.
