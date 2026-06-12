---
category: "NET-FW"
cvss: "9.8"
report_on_external_network_test: true
---
### Servicio SMB Accesible desde Internet (Puerto 445)
El puerto TCP 445 (SMB/CIFS) se encuentra abierto y accesible desde Internet en los sistemas identificados. Exponer SMB directamente a Internet representa un riesgo crítico, ya que este servicio ha sido el vector de explotación de vulnerabilidades catastróficas como EternalBlue (MS17-010) y el ransomware WannaCry. Un atacante externo podría intentar explotar vulnerabilidades conocidas en la implementación de SMB o realizar ataques de fuerza bruta contra cuentas de dominio.

Sistemas afectados:
{==LISTOFIPS==}

{==PROOF OF CONCEPT - e.g., nmap output showing port 445 open==}
#### Impacto: Crítico
La exposición de SMB a Internet permite a cualquier atacante externo intentar explotar vulnerabilidades críticas de ejecución remota de código en el protocolo SMB, lo que podría resultar en la compromisión total del sistema sin necesidad de autenticación previa. Históricamente, vulnerabilidades como EternalBlue han sido utilizadas para comprometer millones de sistemas a nivel mundial.
#### Probabilidad: Crítico
El puerto 445 es activamente escaneado por herramientas automatizadas y actores maliciosos en Internet. La probabilidad de detección y ataque es extremadamente alta. Múltiples vulnerabilidades críticas de SMB tienen exploits públicos ampliamente disponibles y utilizados por herramientas automatizadas de ataque.
#### Recomendación
Se recomienda bloquear de inmediato el acceso al puerto TCP 445 desde Internet mediante reglas de firewall perimetral. Si se requiere acceso a recursos compartidos de red de forma remota, utilizar una VPN con autenticación multifactor como capa previa de acceso. Adicionalmente, verificar que todos los sistemas con SMB expuesto tengan aplicados los parches de seguridad de Microsoft, incluyendo MS17-010.
