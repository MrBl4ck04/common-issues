---
category: "{==APP-CNF/CNF==}"
cvss: "5.3"
generation:
  getIssueContext: |
    return issueGeneration.nessus.helpers.getReportItemsForPluginIds("10079");
  getAffectedSystems: |
    return [...new Set(issueContext.map((x) => x.hostName))].sort((a, b) =>
      a.localeCompare(b)
    );
---
### Servicio FTP con Acceso Anónimo
El{||s} servicio{||s} de Protocolo de Transferencia de Archivos (FTP) disponible{||s} en los sistemas afectados permite{||n} el acceso anónimo:
#### Impacto: Bajo
{==Write access is disabled, and there are no files to download.==}
#### Probabilidad: Medio
Los servidores FTP anónimos pueden ser descubiertos fácilmente mediante herramientas de escaneo automatizado y son un objetivo común para los atacantes.
#### Recomendación
Se recomienda restringir el acceso a usuarios autenticados. Adicionalmente, considerar reemplazar FTP con un protocolo más seguro, como SFTP o FTPS (véase la sección {==XREFFtpInUse==}).
