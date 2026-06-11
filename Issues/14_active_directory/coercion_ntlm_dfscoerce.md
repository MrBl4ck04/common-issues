---
category: "AD"
cvss: "9.8"
---
### Coerción NTLM vía MS-DFSNM (DFSCoerce)
DFSCoerce es una técnica de coerción NTLM que abusa del protocolo MS-DFSNM (Distributed File System Namespace Management) para forzar que un servidor Windows se autentique contra un recurso controlado por el atacante. Si se combina con NTLM relay, puede permitir la obtención de privilegios elevados o incluso el control total del dominio.

Durante la evaluación se confirmó que el servidor es vulnerable a DFSCoerce: el servicio MS-DFSNM está habilitado y responde a solicitudes coercitivas de autenticación NTLM.

{==Evidencia de la verificación de vulnerabilidad==}
#### Impacto: Alto
Una coerción exitosa mediante DFSCoerce deriva en la captura de hashes NTLM del servidor, escalada inmediata a cualquier cuenta del dominio y compromiso total del Active Directory. Esto permite exfiltración masiva de credenciales, alteración de políticas GPO, persistencia permanente y pérdida irreversible de confidencialidad, integridad y disponibilidad organizacional.
#### Probabilidad: Medio
Un atacante autenticado en la red interna (con credenciales de usuario estándar) puede forzar la autenticación NTLM del servidor mediante herramientas públicas. Solo requiere que MS-DFSNM esté habilitado y que exista un objetivo relayeable (AD CS, LDAP, etc.).
#### Recomendación
- Aplicar las actualizaciones de seguridad publicadas por Microsoft para corregir la coerción vía MS-DFSNM.
- Habilitar SMB Signing y LDAP Signing para prevenir ataques de NTLM relay.
- Restringir NTLM en el dominio mediante Group Policy: `Network security: Restrict NTLM`.
- Segmentar la red interna limitando el tráfico RPC y DFS entre estaciones de trabajo y servidores sensibles.
- Si el servicio DFS no es necesario, considerar deshabilitarlo en los servidores críticos.
