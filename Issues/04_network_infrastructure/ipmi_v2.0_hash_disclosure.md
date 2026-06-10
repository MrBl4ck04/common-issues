---
category: "NET"
cvss: "7.5"
generation:
  getIssueContext: |
    return issueGeneration.nessus.helpers.getReportItemsForPluginIds("80101");
  getAffectedSystems: |
    return [...new Set(issueContext.map((x) => x.hostName))].sort((a, b) =>
      a.localeCompare(b)
    );
---
### Divulgación de Hash en IPMI v2.0
El sistema{s||} afectado{s||} permite{n||} la gestión del controlador de placa base utilizando la versión 2.0 de la especificación IPMI.

El proceso de autenticación de la versión 2.0 de la especificación IPMI exige que el servidor envíe al cliente un hash SHA1 o MD5 con sal de la contraseña del usuario solicitado, antes de que el cliente se autentique. Esto significa que un atacante puede obtener el password hash de un usuario simplemente realizando un intento de conexión especificando un usuario válido.

El siguiente ejemplo de prueba de concepto demuestra cómo un atacante podría utilizar herramientas conocidas, como el módulo de Metasploit a continuación, para recuperar hashes IPMI:

```
$ msf auxiliary(ipmi_dumphashes) > run
[+] 192.168.5.13:623 - IPMI - Hash found: Administrator:[...]
```

{==OPTION==} Fue posible descifrar este hash para obtener la contraseña en texto claro, como se comenta en la sección {==XREFWeakIPMIPassword==}.

Puede encontrarse más información sobre esta vulnerabilidad en la siguiente página:

[http://fish2.com/ipmi/remote-pw-cracking.html]()
#### Impacto: Alto
Un atacante que obtenga los password hashes podría intentar descifrarlos y obtener las contraseñas en texto claro, las cuales podrían utilizarse para acceder al controlador de placa base y realizar diversas acciones, incluyendo apagar los sistemas. Esto provocaría una pérdida de disponibilidad de los servicios alojados en dichos sistemas.
#### Probabilidad: Bajo
Si bien obtener los password hashes es sencillo, las contraseñas en uso tendrían que ser débiles para poder ser descifradas. {==OPTION==} Este fue el caso, como se comenta en la sección {==XREFWeakIPMIPassword==}.
#### Recomendación
Dado que esta es una vulnerabilidad en la especificación IPMI, no existe solución para la divulgación de hashes de usuarios. Por lo tanto, es muy importante que se utilicen contraseñas fuertes en las cuentas administrativas. Además, se recomienda deshabilitar IPMI si no es necesario. Si se requiere IPMI, se debe garantizar que el acceso esté restringido únicamente a estaciones de trabajo de gestión de confianza a nivel de firewall, como se comenta en la sección {==XREFInsufficientNetworkSegregation==}.
