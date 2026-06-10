---
category: "CNF"
cvss: "9.8"
---
### Cisco Smart Install Habilitado
Se observó que el dispositivo{s} de red listado{s||} tiene habilitada la función de gestión Cisco Smart Install{:||.}

El protocolo Smart Install se utiliza para configurar dispositivos de red recién desplegados; sin embargo, no requiere autenticación. Por lo tanto, permite a un atacante anónimo tomar control total de los dispositivos, incluyendo la actualización de ajustes de configuración, la ejecución de comandos privilegiados o la modificación de la versión IOS instalada. Puede encontrarse más información en el siguiente aviso de seguridad de Cisco:

[https://tools.cisco.com/security/center/content/CiscoSecurityAdvisory/cisco-sa-20170214-smi]()
#### Impacto: Alto
Un atacante anónimo puede tomar control total de los dispositivos de red, lo que potencialmente le permitiría interceptar el tráfico en la red, evadir restricciones de seguridad o causar una denegación de servicio.
#### Probabilidad: Medio
Existe código de explotación disponible públicamente para esta vulnerabilidad, y se ha observado que es activamente explotada. Sin embargo, existe un elemento de riesgo al apuntar a dispositivos de red, y los cambios en la configuración de estos dispositivos podrían ser identificados y registrados por otros sistemas.
#### Recomendación
Se recomienda deshabilitar Smart Install en todos los dispositivos de red ejecutando el siguiente comando en modo enable:

```
no vstack
```
