---
category: "CNF"
cvss: "5.3"
---
### VPN Revela Información de Versión
El dispositivo{s||} VPN afectado{s||} expone{n||} su{s||} versión en respuesta a solicitudes específicas del Intercambio de Claves de Internet (IKE).

```
{==$ ike-scan COMMAND==}
{==OUTPUT==}
```
#### Impacto: Bajo
La información de versión puede ser útil para un atacante al buscar vulnerabilidades conocidas. Se expone información innecesaria del sistema que podría resultar en la facilitación de ataques dirigidos al dispositivo.
#### Probabilidad: Medio
Esta información puede obtenerse fácilmente utilizando herramientas de escaneo IKE.
#### Recomendación
Se recomienda contactar a {==VENDOR==} y solicitar un parche para esta vulnerabilidad.
