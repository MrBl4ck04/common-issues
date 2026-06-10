---
category: "UPD"
cvss: "TBC"
---
### Versiones Desactualizadas y Sin Soporte de Software
{==Las estaciones de trabajo y servidores muestreados==} listados anteriormente ejecutan versiones antiguas de software cliente. La siguiente lista muestra ejemplos de versiones antiguas de software cliente y servidor identificados. En algunos casos, las versiones instaladas también dejaron de contar con soporte del fabricante correspondiente. Cabe señalar que esta lista no es exhaustiva.

Software Cliente
{==
 * Adobe AIR
 * Adobe Reader
 * Cisco AnyConnect
 * Microsoft Visio
 * Java
==}
#### Impacto: Alto
Existen numerosas vulnerabilidades de seguridad en las versiones antiguas del software mencionado. En algunos casos, {==existen exploits disponibles públicamente que se utilizan activamente==}.
#### Probabilidad: Alto
Este problema podría ser explotado por un atacante remoto, y el software cliente, como {==Adobe Reader==}, es un objetivo extremadamente habitual para los atacantes debido a la gran cantidad de vulnerabilidades presentes en el software. El éxito de la explotación puede depender de la configuración del sistema específico.
#### Recomendación
Se recomienda asegurarse de que la gestión centralizada de parches esté configurada para el software de terceros, que cubra todos los hosts y que las actualizaciones identificadas se apliquen con prontitud. Se sugiere también utilizar una herramienta de análisis de vulnerabilidades para verificar la presencia de actualizaciones de seguridad pendientes. Se recomienda revisar las políticas de gestión de parches para software de terceros y considerar la implementación de restricciones de software en las estaciones de trabajo para evitar que los usuarios instalen software que no será actualizado.

{==OPTION M365==} Se recomienda asegurarse de que el software instalado sea monitoreado para que el personal de TI pueda eliminar o actualizar versiones vulnerables o software que no sea estrictamente necesario. Microsoft Defender Advanced Hunting puede utilizarse para identificar software vulnerable y desactualizado y los sistemas afectados. Por ejemplo, la siguiente consulta mostrará todos los casos de software vulnerable inventariado:

[https://security.microsoft.com/v2/advanced-hunting]()
```
DeviceTvmSoftwareVulnerabilities
| distinct DeviceName, SoftwareVendor, SoftwareName, SoftwareVersion
| sort by SoftwareVendor asc, SoftwareName asc
```

La siguiente consulta mostrará todos los casos de software sin soporte inventariado:

[https://security.microsoft.com/v2/advanced-hunting]()
```
DeviceTvmSoftwareInventory
| where EndOfSupportStatus == "EOS Version"
| distinct DeviceName, SoftwareVendor, SoftwareName, SoftwareVersion, EndOfSupportDate
| sort by SoftwareVendor asc, SoftwareName asc
```

Finalmente, se recomienda asegurarse de que el software instalado sea monitoreado para que el personal de TI pueda eliminar o actualizar versiones vulnerables o software que no sea estrictamente necesario. Por ejemplo, es posible que no todos los usuarios necesiten una versión específica de Java. Si se requiere una versión antigua de Java, consulte el siguiente artículo para orientación sobre cómo reducir el riesgo de su uso:

[https://www.dionach.com/blog/minimising-the-risk-of-using-java]()
