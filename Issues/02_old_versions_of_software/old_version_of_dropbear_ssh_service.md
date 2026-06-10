---
category: "UPD"
cvss: "TBC"
---
### Versión Desactualizada del Servicio SSH Dropbear
La versión del servicio SSH Dropbear en el puerto 22 del servidor{s||} afectado{s||} podría estar desactualizada. El banner del servicio reporta que la versión de Dropbear en uso es {==2014.66==}, mientras que la versión estable actual es {==2019.78==}.

La versión específica observada durante las pruebas podría ser vulnerable a vulnerabilidades de {==ejecución remota de código, escalada de privilegios, buffer overflow y divulgación remota de memoria==}, entre las que se incluyen los siguientes ejemplos:

 * Ejecución de código arbitrario ({==CVE-2016-7406, CVE-2016-7407..==})
 * Divulgación remota de memoria ({==CVE-2016-7409==})
 * Escalada de privilegios remota ({==CVE-2004-2486==})
 * Buffer overflow ({==CVE-2005-4178==})

Más información sobre las posibles vulnerabilidades de seguridad asociadas a versiones antiguas de Dropbear SSH puede encontrarse en el siguiente enlace:

[https://matt.ucc.asn.au/dropbear/CHANGES]()
#### Impacto: Alto
Un atacante podría potencialmente explotar esta vulnerabilidad para obtener acceso al servidor{s||} o para realizar un ataque de denegación de servicio contra el mismo.
#### Probabilidad: Bajo
Si bien existe un gran número de vulnerabilidades, muchas de ellas requieren acceso autenticado o configuraciones específicas para ser explotables.
#### Recomendación
Se recomienda actualizar a la última versión estable y segura de Dropbear SSH, disponible en la siguiente URL:

[https://matt.ucc.asn.au/dropbear]()
