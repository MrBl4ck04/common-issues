---
category: "ATH"
cvss: "5.8"
generation:
  getIssueContext: |
    return issueGeneration.nessus.helpers.getReportItemsForPluginIds("63478");
  getAffectedSystems: |
    return [...new Set(issueContext.map((x) => x.hostName))].sort((a, b) =>
      a.localeCompare(b)
    );
---
### Autenticación LM y NTLMv1 Habilitada
Los sistemas afectados permiten el uso de los protocolos de autenticación LM y NTLMv1. Estos protocolos son criptográficamente débiles y podrían permitir a un atacante que intercepte el tráfico obtener credenciales de cuentas en el dominio {==DOMAIN==}.

El siguiente ejemplo muestra cómo fue posible utilizar la herramienta {==PetitPotam/Printerbug==} para forzar una autenticación desde el host en {==HOSTNAME==} y capturar el hash NTLMv1 de la cuenta del equipo en el servidor del atacante con una herramienta como Responder:

{==PoC==}

{==OPTION==} Tenga en cuenta que, dado que los controladores de dominio están afectados por este problema, sería posible que un atacante descifre este hash y comprometa el dominio de Active Directory{== como se comenta en la sección XREF_to_exploitation_path==}.
#### Impacto: Medio
{==NOTE: increase impact to High if DC or highly privileged servers is vulnerable==}
Un atacante que intercepte con éxito una solicitud de autenticación podría descifrar los hashes interceptados para obtener credenciales que se puedan utilizar para obtener acceso no autorizado a los sistemas de {==CLIENTNAME==}. {==OPTIONAL==} Esto podría permitirle comprometer la red interna si se compromete un hash de un controlador de dominio.
#### Probabilidad: Medio
{==NOTE: increase likelihod to High if flat network==} Es sencillo para un atacante con credenciales de dominio válidas forzar una solicitud de autenticación. Además, existen varias herramientas disponibles para descifrar los hashes obtenidos. {==OPTION==} Sin embargo, el atacante necesitaría poder interceptar la respuesta del sistema objetivo.
#### Recomendación
Se recomienda deshabilitar el uso de los protocolos LM y NTLMv1 configurando el siguiente valor de Group Policy en "Send NTLMv2 response only/refuse LM and NTLM".

```
Computer Configuration -> Windows Settings -> Security Settings -> Security Options -> "Network security: LAN Manager authentication level"
```

Tenga en cuenta que esto puede causar problemas de compatibilidad con clientes heredados. Consulte los siguientes artículos de Microsoft para obtener más información.

[https://learn.microsoft.com/en-us/previous-versions/tn-archive/cc512606(v=technet.10)]()
[https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-server-2003/cc738867(v=ws.10)]()
