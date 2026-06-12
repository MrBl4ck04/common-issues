---
category: "NET-SVC"
cvss: "7.5"
report_on_external_network_test: true
---
### Divulgación Remota de Memoria en Citrix NetScaler — CVE-2025-5777
La versión del firmware de Citrix NetScaler ADC/Gateway identificada en el entorno es vulnerable a CVE-2025-5777, una vulnerabilidad de lectura fuera de límites de buffer (buffer over-read) que permite a un atacante no autenticado leer contenido arbitrario de la memoria del proceso en ejecución. La explotación puede revelar información sensible almacenada en memoria, incluyendo claves criptográficas, tokens de sesión activos o credenciales en tránsito.

Sistema afectado:
{==SYSTEMIP/HOSTNAME==} — versión {==NETSCALER_VERSION==}

{==PROOF OF CONCEPT - Include HTTP request/response demonstrating memory leak==}
#### Impacto: Alto
Un atacante podría extraer información sensible de la memoria del appliance, como credenciales de sesiones VPN activas, tokens de autenticación o material criptográfico. Esta información podría utilizarse para suplantar usuarios legítimos o descifrar comunicaciones previamente capturadas.
#### Probabilidad: Alto
La vulnerabilidad es explotable de forma remota sin necesidad de autenticación. Los appliances Citrix NetScaler suelen estar expuestos directamente a Internet como gateways de acceso remoto, lo que amplía la superficie de ataque. Exploits de prueba de concepto han sido publicados por investigadores de seguridad.
#### Recomendación
Se recomienda actualizar el firmware de Citrix NetScaler ADC/Gateway a una versión parcheada según el boletín de seguridad de Citrix correspondiente a CVE-2025-5777. Como medida temporal, restringir el acceso al portal de administración y NetScaler Gateway únicamente a IPs de confianza mediante listas de control de acceso (ACL).

Véase el siguiente aviso de seguridad de Citrix para más información:

[https://support.citrix.com/s/article/CTX677693]()
