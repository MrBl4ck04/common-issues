---
category: "CNF"
cvss: "9.8"
---
### Ejecución Remota de Código por Fragmentación IKE en Cisco ASA
El dispositivo{s||} Cisco listado{s||} anteriormente {están||está} afectado por una vulnerabilidad en la implementación de Internet Key Exchange (IKE) en el servicio que se ejecuta en el puerto 500 (CVE-2016-1287).

Una condición de desbordamiento puede ser provocada debido a la validación incorrecta de datos suministrados por el usuario al manejar paquetes UDP. Un atacante no autenticado podría explotar este problema para ejecutar código malicioso de forma remota y comprometer completamente el dispositivo Firewall afectado. Esto podría exponer servicios internos y permitir conexiones entrantes no autorizadas.

El ejemplo a continuación muestra paquetes UDP especialmente diseñados siendo enviados al dispositivo mediante un script de verificación de código abierto. La respuesta indica que el dispositivo es vulnerable.

{==PoC/script output==}

Más información relacionada con este problema se puede encontrar en la siguiente URL:

[https://tools.cisco.com/security/center/content/CiscoSecurityAdvisory/cisco-sa-20160210-asa-ike]()

Se indica que, si bien se confirmó que el dispositivo es vulnerable como se muestra anteriormente, no se intentó la explotación activa para obtener ejecución remota de código, ya que existe una alta probabilidad de que esto provoque una caída del dispositivo y afecte las operaciones del negocio.
#### Impacto: Alto
Un atacante podría aprovechar esta vulnerabilidad para ejecutar código de forma remota en el dispositivo afectado y potencialmente realizar acciones privilegiadas, como permitir conexiones entrantes a la red o exponer servicios internos. Esto podría derivar en acceso remoto y compromiso de la red interna. Además, un atacante podría causar una denegación de servicio al provocar una caída del dispositivo.
#### Probabilidad: Alto
Esta vulnerabilidad ha sido divulgada públicamente y existen exploits disponibles para aprovechar activamente esta condición de desbordamiento. Herramientas de escaneo automatizadas son capaces de detectar esta vulnerabilidad de forma remota. Además, no se requiere autenticación para explotar esta vulnerabilidad.
#### Recomendación
Se recomienda instalar la última versión del software Cisco ASA en el dispositivo. Consulte los siguientes recursos para obtener más información sobre la actualización del software Cisco ASA:

[https://www.cisco.com/c/en/us/td/docs/security/asa/upgrade/asa-upgrade.html]()
