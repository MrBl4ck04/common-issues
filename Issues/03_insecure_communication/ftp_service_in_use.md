---
category: "{==APP-DAT/NET==}"
cvss: "6.5"
generation:
  getIssueContext: |
    return issueGeneration.nessus.helpers.getReportItemsForPluginIds("10092");
  getAffectedSystems: |
    return [...new Set(issueContext.map((x) => x.hostName))].sort((a, b) =>
      a.localeCompare(b)
    );
  getPlaceholderContent: |
    return [...new Set(issueContext.map((x) => x.serviceName))]
      .sort((a, b) => a.localeCompare(b))
      .map((x) => `* ${x}`)
      .join("\n");
---
### Servicio FTP en Uso
El sistema afectado{s||} {están||está} ejecutando un servicio de Protocolo de Transferencia de Archivos (FTP). FTP es un protocolo inseguro en el sentido de que no está cifrado. Cualquier persona que intercepte los datos que pasan entre el cliente FTP y el servidor FTP podrá leer la comunicación en texto claro, incluyendo inicios de sesión, contraseñas y archivos descargados. {==OPTIONAL==} Tenga en cuenta que, aunque el cifrado está disponible mediante el comando STARTTLS {==en algunos servidores==}, esto no se aplica de manera obligatoria.

{==PLACEHOLDER==}
#### Impacto: Medio
Si alguien pudiera interceptar los datos que pasan en texto claro por la red, el nombre de usuario y la contraseña podrían verse comprometidos, permitiendo el acceso no autorizado al servidor FTP.
#### Probabilidad: Bajo
Para interceptar las contraseñas en texto claro de la red, un atacante en otro host necesitaría utilizar un ataque como el de envenenamiento ARP.
#### Recomendación
Se recomienda reemplazar el servicio FTP con un protocolo más seguro como SFTP, o tunelizar FTP sobre SSL.

{==OPTION IF MICROSOFT==} El servicio Microsoft IIS en uso puede configurarse para requerir SSL. La siguiente URL proporciona los pasos de configuración detallados:

[https://docs.microsoft.com/en-gb/iis/configuration/system.applicationhost/sites/site/ftpserver/security/ssl]()
