---
category: "UPD"
cvss: "9.1"
---
### Números de Secuencia TCP Predecibles
El sistema{s||} afectado{s||} {utilizan||utiliza} un algoritmo débil para generar números de secuencia TCP. Esto podría permitir a un atacante inyectar paquetes en flujos TCP. Tenga en cuenta que este problema fue identificado mediante escaneo automatizado y, por tanto, podría ser un falso positivo.

{==HOSTS==}
#### Impacto: Medio
Si un equipo utiliza números de secuencia predecibles, un atacante podría predecirlos y realizar un ataque de intermediario (man in the middle) inyectando paquetes en el flujo TCP. También existe la posibilidad de que un atacante establezca conexiones TCP falsificadas o termine conexiones existentes. Esto podría resultar en una denegación de servicio a nivel de red más que en un ataque de intermediario.
#### Probabilidad: Bajo
Este problema es difícil de explotar y solo atacantes muy motivados intentarían aprovecharlo.
#### Recomendación
Se recomienda actualizar el servidor al kernel más reciente disponible. Más detalles sobre este problema están disponibles en la siguiente URL:

[https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2011-3188]()
