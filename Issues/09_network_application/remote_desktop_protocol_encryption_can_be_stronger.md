---
category: "CNF"
cvss: "3.7"
generation:
  getIssueContext: |
    return issueGeneration.nessus.helpers.getReportItemsForPluginIds("57690");
  getAffectedSystems: |
    return [...new Set(issueContext.map((x) => x.hostName))].sort((a, b) =>
      a.localeCompare(b)
    );
---
### El Cifrado del Protocolo de Escritorio Remoto Puede Ser Más Robusto
El Protocolo de Escritorio Remoto (RDP) es ampliamente utilizado en toda la red {==DOMAIN==} para la administración remota de sistemas en producción. En la mayoría de los casos, el nivel de cifrado para las comunicaciones RDP estaba configurado en "2 - Client Compatible". Existen dos niveles de cifrado superiores compatibles con las comunicaciones RDP: "3 - High" y "4 - FIPS Compliant".
#### Impacto: Medio
Un atacante podría interceptar y descifrar comunicaciones que utilizan la configuración de cifrado "2 - Client Compatible" con el fin de obtener credenciales o información sensible. Esto podría resultar en el acceso no autorizado a sistemas o datos confidenciales.
#### Probabilidad: Bajo
Las conexiones RDP utilizadas en {==CLIENTNAME==} emplean autenticación Kerberos para proporcionar autenticación mutua y también soportan el cifrado de las comunicaciones RDP. Un atacante necesitaría explotar una debilidad tanto en RDP como en Kerberos para lanzar exitosamente un ataque de intermediario.
#### Recomendación
Se recomienda habilitar el nivel de cifrado más alto — "4 - FIPS Compliant" donde sea compatible, y "3 - High" como mínimo para todas las comunicaciones RDP. También se recomienda utilizar certificados digitales de confianza para agregar un nivel adicional de autenticación en las comunicaciones RDP.
