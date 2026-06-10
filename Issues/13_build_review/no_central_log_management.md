---
category: "LOG"
cvss: "N/A"
---
### Sin Gestión Centralizada de Registros
No se identificó ningún sistema de recopilación y almacenamiento centralizado de registros del sistema para el servidor{s below:|| en HOSTNAME.}
#### Impacto: Medio
Un atacante podría modificar o borrar los registros de eventos existentes si logra comprometer un sistema. Esto podría resultar en que los eventos solo se almacenen localmente durante un período limitado antes de ser sobrescritos, dificultando o imposibilitando cualquier investigación forense posterior.
#### Probabilidad: Bajo
Los registros de eventos se utilizan principalmente para diagnósticos, y las situaciones en las que se requieren para investigaciones forenses son relativamente poco frecuentes. Es posible que existan registros adicionales a nivel de red.
#### Recomendación
Se recomienda implementar un sistema centralizado de recopilación y archivo de registros, de modo que los eventos de todos los sistemas se consoliden en una única ubicación y se conserven durante un período de tiempo adecuado, como 90 días.
