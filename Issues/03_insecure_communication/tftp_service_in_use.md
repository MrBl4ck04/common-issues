---
category: "{==APP-DAT/NET==}"
cvss: "6.5"
generation:
  getIssueContext: |
    return issueGeneration.nessus.helpers.getReportItemsForPluginIds("11819");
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
### Servicio TFTP en Uso
El sistema afectado{s||} {están||está} ejecutando un servidor de Protocolo Trivial de Transferencia de Archivos (TFTP) sobre el puerto UDP 69.

TFTP es un protocolo inseguro en el sentido de que no autentica al cliente y no está cifrado. Un atacante que adivine correctamente los nombres de los archivos alojados por el servidor TFTP podrá descargarlos. Además, cualquier persona que intercepte los datos que pasan entre el cliente TFTP y el servidor TFTP podrá leer la comunicación en texto claro.
#### Impacto: Medio
Normalmente, los servidores TFTP se utilizan para alojar archivos de configuración del sistema y binarios del sistema. Si un atacante descargara exitosamente estos archivos, la información obtenida podría utilizarse para llevar a cabo otros ataques contra los recursos de la red.
#### Probabilidad: Bajo
Un atacante tendría que utilizar un ataque de diccionario o de fuerza bruta para descubrir los nombres de los archivos alojados por el servidor TFTP.
#### Recomendación
Si el servicio TFTP no está siendo utilizado, se recomienda deshabilitarlo. De lo contrario, se recomienda modificar las reglas del firewall para permitir el acceso a este servicio únicamente desde direcciones IP de confianza.
