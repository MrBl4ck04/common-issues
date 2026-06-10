---
category: "CNF"
cvss: "5.3"
---
### Reflexión NTLM mediante Microsoft EFSRPC
{==NOTE: only report the unauthenticated vector of PetitPotam; the authenticated exploit shuold not be report as MS said it's a design flaw and won't be fixed==}
Los sistemas afectados son vulnerables a una falla de seguridad en el protocolo Encrypting File System Remote (EFSRPC) conocida como "PetitPotam" (CVE-2021-36942). EFSRPC está habilitado por defecto en todas las máquinas Windows y típicamente se utiliza para mantener y gestionar datos cifrados que se almacenan de forma remota y se acceden a través de una red.

PetitPotam permite a un atacante no autenticado forzar a un servidor remoto a autenticarse en un sistema arbitrario bajo su control a través del protocolo SMB, divulgando el hash NTLM de la cuenta de equipo del servidor. La siguiente prueba de concepto muestra cómo fue posible realizar este ataque contra el sistema en {==HOSTNAME==}.

{==Proof of concept==}
#### Impacto: Medio
Un atacante puede forzar a cualquier máquina Windows, incluyendo servidores sensibles como los controladores de dominio, a intentar conectarse a un sistema elegido por el atacante. Esto permite capturar el hash NTLMv2 de la cuenta de equipo. Un atacante podría utilizar las credenciales capturadas para obtener acceso administrativo a sistemas dentro de la red y escalar privilegios para comprometer el entorno de Active Directory.
#### Probabilidad: Medio
Existen herramientas públicas disponibles para explotar este problema, lo que permite a los atacantes capturar fácilmente el hash NTLM de cuentas de equipo. Sin embargo, un atacante necesitaría explotar otra vulnerabilidad, como {==retransmisión NTLM o ADCS==}, para aprovechar este problema (véase la sección {==XREF retransmisión NTLM o problema ADCS==}).
#### Recomendación
Se recomienda asegurarse de que las actualizaciones de seguridad relevantes estén instaladas, tal como se detalla en el siguiente artículo:

[https://msrc.microsoft.com/update-guide/en-US/vulnerability/CVE-2021-36942]()

Nótese que este parche solo corrige el vector no autenticado de PetitPotam y que actualmente no existe ningún parche disponible para el vector autenticado de este exploit. Por lo tanto, asegurarse de que los sistemas dentro de la red estén protegidos contra ataques de retransmisión aplicando las funcionalidades de firma SMB y LDAP y monitoreándolos para detectar este ataque.
