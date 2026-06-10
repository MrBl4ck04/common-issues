---
category: "{==APP-CNF/CNF==}"
cvss: "5.3"
---
### NTP Revela Información del Host
Es posible determinar información sobre el sistema{s||} afectado{s||} consultando las variables del Protocolo de Tiempo de Red (NTP), incluyendo el descriptor del sistema operativo y los ajustes de tiempo, como se muestra a continuación.
#### Impacto: Bajo
Aunque esto no permite a un atacante causar daño inmediato a la red, expone de forma innecesaria información útil que podría ayudar a formular una estrategia de ataque.
#### Probabilidad: Medio
El envío de una consulta a NTP es una técnica de recopilación de información sencilla y habitual.
#### Recomendación
Se recomienda restringir el acceso predeterminado para ignorar todos los paquetes de información NTP. Actualizar el software del servidor NTP si es necesario. Se debe garantizar que el servidor{es||} NTP esté{n||} actualizado{s||} a la última versión disponible, ya que versiones antiguas han sido vulnerables a problemas de buffer overflow.
