---
category: "{==APP-DAT/NET==}"
cvss: "6.5"
generation:
  getIssueContext: |
    return issueGeneration.nessus.helpers.getReportItemsForPluginIds("10281");
  getAffectedSystems: |
    return [...new Set(issueContext.map((x) => x.hostName))].sort((a, b) =>
      a.localeCompare(b)
    );
  getPlaceholderContent: |
    return [...new Set(issueContext.map((x) => x.serviceName))]
      .sort((a, b) => a.localeCompare(b))
      .map((x) => `* ${x}`)
      .join("\n")
---
### Servicio Telnet en Uso
El sistema afectado{s||} {están||está} ejecutando el servicio Telnet. Telnet es un protocolo inseguro en el sentido de que no está cifrado. Cualquier persona que intercepte los datos que pasan entre el cliente Telnet y el servidor Telnet podrá leer la comunicación en texto claro, incluyendo inicios de sesión y contraseñas.

{==PLACEHOLDER==}
#### Impacto: Medio
Si alguien pudiera interceptar los datos que pasan en texto claro por la red, el nombre de usuario y la contraseña podrían verse comprometidos, permitiendo el acceso no autorizado al host{||s}.
#### Probabilidad: Bajo
Para interceptar las contraseñas en texto claro de la red, un atacante en otro host necesitaría utilizar un ataque como el de envenenamiento ARP.
#### Recomendación
Se recomienda reemplazar el servicio Telnet{||s} con un protocolo más seguro como SSH.
