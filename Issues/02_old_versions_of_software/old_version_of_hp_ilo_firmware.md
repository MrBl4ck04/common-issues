---
category: "UPD"
cvss: "TBC"
---
### Versión Desactualizada del Firmware HP iLO
El sistema{s||} afectado{s||} ejecuta una versión desactualizada del firmware de gestión HP Integrated Lights Out (iLO) {==VERSION==}, mientras que la última versión del firmware HP iLO es {==VERSION==}. La versión en uso presenta una vulnerabilidad de seguridad crítica ({==CVE-2017-12542==}) que puede derivar en el compromiso total del controlador, como se demuestra a continuación.

{==HOSTS==}

Fue posible explotar esta vulnerabilidad para agregar el usuario {==USERNAME==} como administrador del controlador utilizando un script disponible públicamente, como se muestra a continuación:

{==POC==}

Más detalles sobre este ataque pueden encontrarse en la siguiente URL:

[https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2017-12542]()
#### Impacto: Alto
Un atacante puede aprovechar esta vulnerabilidad para comprometer totalmente el dispositivo{s||} listado{s||} anteriormente. Esto podría utilizarse para lanzar otros ataques contra el servidor, como intentar acceder al sistema operativo host a través de la consola remota o causar una denegación de servicio.
#### Probabilidad: Alto
La información de versión puede identificarse fácilmente en la interfaz web del dispositivo y las herramientas de análisis públicas detectarían este problema. Adicionalmente, existe código de exploit disponible públicamente que puede utilizarse para explotar esta vulnerabilidad de forma fiable.
#### Recomendación
Se recomienda actualizar el firmware de HP iLO a la última versión compatible. Más información disponible en la siguiente URL:

[https://support.hpe.com/hpsc/doc/public/display?docId=hpesbhf03769en_us]()
