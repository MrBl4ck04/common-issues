---
category: "{==APP-CNF/CNF==}"
cvss: "5.3"
---
### Fuga de Información en el Balanceador de Carga de Red
El servidor{es||} web afectado{s||} parece{n||} utilizar un dispositivo {==NAME==} para el Balanceo de Carga de Red (NLB). La información del banner HTTP expuesta por este dispositivo NLB se muestra a continuación:

{==INFORMATION==}
#### Impacto: Bajo
Se revela información innecesaria del sistema.
#### Probabilidad: Medio
Esta información se presenta en las cabeceras HTTP, por lo que un simple escaneo o captura de banner obtendría esta información.
#### Recomendación
Se recomienda revisar la información expuesta y realizar una evaluación de riesgos para determinar si esta información es aceptable. De no serlo, se debe modificar la configuración del NLB para eliminar esta información. La documentación del proveedor proporciona más información sobre cómo hacerlo.

{==VENDOR URL==}
