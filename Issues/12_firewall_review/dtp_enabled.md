---
category: "CNF"
cvss: "TBA"
---
### DTP Habilitado
Se encontró que el Protocolo de Troncalización Dinámica (DTP) estaba habilitado en la{s||} interfaz{es||} del dispositivo{s||} mencionado anteriormente. DTP se utiliza para negociar la troncalización de Redes de Área Local Virtuales (VLAN) entre switches. Cuando está habilitado, el switch puede negociar dinámicamente la troncalización con un switch conectado sin necesidad de configuración manual.

Una vez que la negociación es exitosa, cualquier VLAN configurada para trunking tendrá permitido el paso entre los dispositivos conectado{s||}. Si no se han especificado VLANs concretas, se permitirá el paso de todas las VLANs por el trunk.
#### Impacto: Medio
Un atacante con acceso a la red interna podría intentar negociar un enlace trunk con el dispositivo para obtener acceso a todas las VLANs configuradas en el trunk. Esto podría permitirle eludir la segmentación de red utilizada para restringir el acceso entre VLANs, comprometiendo potencialmente dispositivos sensibles.
#### Probabilidad: Bajo
Existen herramientas públicas que un atacante puede usar para negociar acceso trunk con el switch. Sin embargo, el atacante necesitaría estar conectado a la red interna para explotar esta vulnerabilidad.
#### Recomendación
Si no es necesario, se recomienda deshabilitar DTP en las interfaces del dispositivo. Considere configurar los puertos del switch en modo de acceso. Esto puede lograrse utilizando el siguiente comando de interfaz. Si DTP es necesario, solo representa un riesgo bajo; considere realizar una evaluación de riesgos interna sobre mantenerlo habilitado.

```
switchport mode access
```
