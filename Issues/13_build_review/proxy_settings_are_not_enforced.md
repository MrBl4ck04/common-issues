---
category: "NET"
cvss: "N/A"
---
### Configuración de Proxy No Aplicada
La configuración del proxy en el {==laptop==} de muestra no está siendo aplicada de forma obligatoria. Esto significa que cualquier usuario normal puede modificar la configuración del proxy para obtener acceso irrestricto a Internet, como se muestra en la siguiente imagen:

{==SCREENSHOT==}
#### Impacto: Medio
Un atacante podría descargar material malicioso o inapropiado e introducirlo en la red interna, o exfiltrar datos sensibles fuera de la red. Esto podría resultar en la introducción de malware en el entorno o en la fuga de información confidencial, ya sea de forma intencional o accidental, a través de plataformas de terceros como aplicaciones web, soluciones de correo o software como Dropbox.
#### Probabilidad: Medio
Es sencillo modificar la configuración del proxy a nivel de sistema en Windows desde múltiples ubicaciones.
#### Recomendación
Se recomienda aplicar la configuración del proxy mediante Directiva de Grupo en todos los {==workstations and laptops==}, y utilizar un servicio de proxy hospedado externamente para equipos portátiles u otros sistemas que se encuentren fuera de la red de {==CLIENTNAME==}. Además, considerar bloquear las conexiones salientes a nivel del firewall o, alternativamente, enrutar el tráfico de todos los sistemas fuera de la red a través de una conexión VPN.
