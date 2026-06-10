---
category: "UPD"
cvss: "TBC"
---
### Instalación Inconsistente de Actualizaciones de Windows
Los servidores afectados {tenían||tenía} instaladas las últimas actualizaciones de Windows en el momento de las pruebas; sin embargo, la inspección del historial de actualizaciones mostró que no se instalaron actualizaciones entre el {==DATE==} y el {==DATE==}:

{==SCREENSHOT==}
#### Impacto: Alto
El servidor{s||} no recibió actualizaciones durante aproximadamente {==NUMBER==} meses, lo que lo hizo progresivamente más vulnerable durante ese período a la explotación remota y a la escalada de privilegios local.
#### Probabilidad: Alto
Durante ese período se publicaron un gran número de vulnerabilidades, algunas de las cuales tenían código de exploit público disponible. {==OPTION==} Las actualizaciones automáticas no están configuradas en el servidor{s||}, lo que sugiere que estas actualizaciones fueron instaladas manualmente y que este problema probablemente se repetirá en el futuro.
#### Recomendación
Se recomienda revisar los procesos de gestión de parches existentes para garantizar que las actualizaciones se instalen de forma consistente y oportuna, por ejemplo como parte de un ciclo de parcheo mensual. Se sugiere también realizar análisis de vulnerabilidades autenticados periódicamente en los sistemas para identificar actualizaciones pendientes.
