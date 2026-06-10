---
category: "CNF"
cvss: "TBA"
---
### Sin Umbrales de LSA para OSPF
La configuración de OSPF (Open Shortest Path First) en el dispositivo{s||} indicado no tenía configurado un umbral para los mensajes de anuncio de estado de enlace (LSA). OSPF es un protocolo de enrutamiento que puede configurarse para actualizar dinámicamente la tabla de enrutamiento con cambios en la topología de red. OSPF utiliza LSA para comunicar cambios a otros routers y actualizar la propia base de datos de estado de enlace (LSDB) del router. Los dispositivos pueden configurarse con un umbral de mensajes LSA para limitar el número de mensajes LSA procesados por el dispositivo.
#### Impacto: Medio
Un atacante podría realizar un ataque de denegación de servicio (DoS) contra OSPF inundando el dispositivo con mensajes LSA. Esto podría resultar en la interrupción del servicio de enrutamiento.
#### Probabilidad: Bajo
Existen herramientas públicas que pueden utilizarse para realizar un DoS inundando el dispositivo con mensajes LSA.
#### Recomendación
Se recomienda limitar el número de mensajes OSPF LSA aceptados por el dispositivo añadiendo el siguiente comando de router a la configuración del dispositivo afectado:

```
max-lsa threshold
```
