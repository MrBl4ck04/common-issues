---
category: "CNF"
cvss: "TBA"
---
### Prioridades Bajas de Router OSPF
El Protocolo de Primero el Camino más Corto Abierto (OSPF) es un protocolo de enrutamiento utilizado para actualizar dinámicamente las tablas de enrutamiento en respuesta a cambios en la topología de la red. Se pueden configurar múltiples routers en una red para tolerancia a fallos; en ese caso, el router con la mayor prioridad tendrá precedencia. Las prioridades de los routers pueden variar de 0 a 255.

Si se establece en 0, el router no se convertirá en el router designado ni en el router designado de respaldo. Si dos routers tienen la misma prioridad, el router con el Identificador (ID) de router más alto tendrá precedencia.
#### Impacto: Medio
Un atacante que pueda configurar OSPF con la configuración de autenticación correspondiente podría establecer una prioridad más alta en un dispositivo malicioso para tomar precedencia sobre el router existente. Si un atacante logra controlar un dispositivo de enrutamiento, podría monitorear el tráfico de red enviado entre segmentos y realizar diversos ataques de hombre en el medio.
#### Probabilidad: Bajo
El atacante necesitaría acceso a un segmento de red donde pudiera participar en el enrutamiento OSPF. Primero tendría que determinar la configuración OSPF existente. Si se utilizan credenciales de autenticación, el atacante podría extraerlas de los paquetes de red capturados. Las herramientas disponibles públicamente pueden facilitar cada paso de este proceso.
#### Recomendación
Se recomienda configurar una prioridad OSPF de 255 en uno de los routers para garantizar que se convierta en el router designado. En dispositivos Cisco, la prioridad OSPF puede configurarse con el siguiente comando de interfaz:

```
ip ospf priority priority-no
```
