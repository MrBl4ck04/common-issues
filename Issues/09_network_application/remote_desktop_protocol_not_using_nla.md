---
category: "CNF"
cvss: "3.4"
generation:
  getIssueContext: |
    return issueGeneration.nessus.helpers.getReportItemsForPluginIds("58453");
  getAffectedSystems: |
    return [...new Set(issueContext.map((x) => x.hostName))].sort((a, b) =>
      a.localeCompare(b)
    );
---
### Protocolo de Escritorio Remoto Sin Usar NLA
El Protocolo de Escritorio Remoto (RDP) es ampliamente utilizado en toda la red de {==CLIENTNAME==} para la administración remota de sistemas en producción. La mayoría de estos sistemas no utilizaban la Autenticación a Nivel de Red (NLA) para proteger la comunicación entre el cliente RDP y el host de sesión RDP.

NLA es una función de seguridad introducida en Microsoft Windows Vista y Microsoft Windows Server 2008, y está habilitada por defecto. Los sistemas cliente que ejecutan Windows XP SP3 o posterior pueden soportar conexiones a un servidor con NLA habilitado mediante un cambio en el registro, pero no pueden aceptar conexiones entrantes con NLA habilitado.

El siguiente artículo proporciona más información sobre el uso de NLA para conexiones RDP:

[https://docs.microsoft.com/en-gb/previous-versions/windows/it-pro/windows-server-2008-R2-and-2008/cc732713(v=ws.11)]()
#### Impacto: Medio
Un atacante podría lanzar ataques de intermediario contra las conexiones RDP que no utilicen NLA. Esto podría resultar en la interceptación de credenciales o información sensible transmitida durante la sesión.
#### Probabilidad: Bajo
Las conexiones RDP utilizadas en {==CLIENTNAME==} emplean autenticación Kerberos para proporcionar autenticación mutua y también soportan el cifrado de las comunicaciones RDP. Un atacante necesitaría explotar una debilidad tanto en RDP como en Kerberos para lanzar exitosamente un ataque de intermediario.
#### Recomendación
Se recomienda habilitar NLA en todos los sistemas que lo soporten. Tenga en cuenta que esto podría afectar la disponibilidad en algunos sistemas heredados que no admiten NLA.
