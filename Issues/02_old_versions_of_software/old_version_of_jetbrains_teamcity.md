---
category: "APP-SVC"
cvss: "9.8"
report_on_external_network_test: true
---
### Versión Antigua de JetBrains TeamCity con Vulnerabilidades Críticas de RCE
La versión del servidor JetBrains TeamCity identificada en el entorno es obsoleta y contiene vulnerabilidades críticas de ejecución remota de código (RCE) sin autenticación. Las versiones anteriores a {==FIXED_VERSION==} son vulnerables a {==CVE-2024-27198 / CVE-2023-42793==}, que permiten a un atacante no autenticado crear cuentas de administrador en la instancia de TeamCity y ejecutar comandos arbitrarios en el servidor a través del pipeline de CI/CD.

Sistema afectado:
{==SYSTEMIP/HOSTNAME==} — TeamCity versión {==TEAMCITY_VERSION==}

{==PROOF OF CONCEPT - Include HTTP request demonstrating unauthenticated admin account creation or RCE==}
#### Impacto: Crítico
Un atacante podría comprometer completamente el servidor de CI/CD, con acceso a todos los proyectos, código fuente, credenciales de despliegue y tokens de acceso almacenados. Dado que TeamCity gestiona los pipelines de construcción y despliegue, el compromiso del servidor podría permitir la inyección de código malicioso en artefactos de software, comprometiendo la cadena de suministro de software de la organización.
#### Probabilidad: Crítico
Exploits públicos para las vulnerabilidades mencionadas están ampliamente disponibles y son utilizados activamente por actores maliciosos. Las instancias de TeamCity accesibles desde Internet son objetivos activos de escaneo y explotación automatizada. La explotación no requiere autenticación previa ni interacción del usuario.
#### Recomendación
Se recomienda actualizar JetBrains TeamCity a la versión más reciente disponible de forma inmediata. Si la actualización no puede realizarse de forma inmediata, restringir el acceso al servidor TeamCity únicamente a IPs de confianza mediante firewall. Revisar los logs de acceso en busca de indicios de compromiso previo, incluyendo la creación de cuentas de administrador no autorizadas. Auditar todos los pipelines de CI/CD y artefactos de construcción recientes.

Véase el siguiente aviso de seguridad de JetBrains para más información:

[https://www.jetbrains.com/privacy-security/issues-fixed/]()
