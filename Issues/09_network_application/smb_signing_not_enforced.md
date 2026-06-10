---
category: "CNF"
cvss: "5.3"
generation:
  getIssueContext: |
    return issueGeneration.nessus.helpers.getReportItemsForPluginIds("57608");
  getAffectedSystems: |
    return [...new Set(issueContext.map((x) => x.hostName))].sort((a, b) =>
      a.localeCompare(b)
    );
---
### Firma SMB No Aplicada
La firma SMB no está aplicada en un gran número de sistemas dentro del dominio de Active Directory {==DOMAINNAME==}. Como resultado, los sistemas que no utilizan firma SMB no requerirán que las comunicaciones SMB sean mutuamente autenticadas. {==OPTION==} Los sistemas identificados con la firma SMB deshabilitada se enumeran arriba.
#### Impacto: Medio
Las comunicaciones a través de SMB podrían ser suplantadas o interceptadas mediante un ataque de intermediario por un atacante en la red local, con el fin de acceder a información sensible, eludir la autenticación o interceptar credenciales de usuarios del dominio. Esto podría resultar en el compromiso de cuentas o sistemas críticos.
#### Probabilidad: Medio
Esta vulnerabilidad requiere el uso de otro ataque, como suplantación ARP, envenenamiento DNS o respuesta a los protocolos NetBIOS y LLMNR {==(see section XREF_Broadcast_Protocols_issue)==}. Existen varias herramientas de libre disponibilidad para explotar esto. {==OPTION==}Durante el tiempo asignado para las pruebas, no fue posible explotar esto para obtener acceso privilegiado a los sistemas anteriores.
#### Recomendación
Se recomienda aplicar la firma SMB mediante la configuración de Directivas de Grupo de Active Directory, como se detalla en el artículo de la siguiente URL.

[https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-10/security/threat-protection/security-policy-settings/microsoft-network-server-digitally-sign-communications-always]()

Tenga en cuenta que esto podría afectar la disponibilidad en algunos sistemas heredados o que no sean Windows, por lo que requiere una planificación y pruebas adecuadas.
