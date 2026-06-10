---
category: "CNF"
cvss: "TBA"
---
### MOP Habilitado
El Protocolo de Operación de Mantenimiento (MOP) estaba habilitado en las interfaces del dispositivo{s||} listado anteriormente. MOP se utiliza para servicios de utilidad, como la carga y descarga de software del sistema, pruebas remotas y diagnóstico de problemas.
#### Impacto: Medio
Ejecutar servicios no utilizados amplía la superficie de ataque expuesta del dispositivo y aumenta la probabilidad de que un atacante encuentre una vulnerabilidad de seguridad o identifique el dispositivo mediante fingerprinting.
#### Probabilidad: Bajo
Existen herramientas como DECnet que podrían utilizarse para interactuar con el servicio MOP.
#### Recomendación
Se recomienda deshabilitar MOP en todas las interfaces ethernet agregando el siguiente comando a su configuración. Si MOP es necesario, solo representa un riesgo bajo; considere realizar una evaluación de riesgos interna sobre mantenerlo habilitado.

```
no mop enable
```
