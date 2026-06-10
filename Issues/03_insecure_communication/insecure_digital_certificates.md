---
category: "{==APP-DAT/NET==}"
cvss: "6.5"
generation:
  getIssueContext: |
    let issueContext = new Map();
    [...issueGeneration.nessus.context.querySelectorAll("ReportItem")]
      .map((x) => {
        return {
          name: issueGeneration.nessus.helpers.getServiceNameFromReportItem(x),
          reportItem: x,
          weakKey:
            x.hasAttribute("pluginID") &&
            x.getAttribute("pluginID") === "69551",
          weakHash:
            x.hasAttribute("pluginID") &&
            x.getAttribute("pluginID") === "35291",
          untrusted:
            x.hasAttribute("pluginID") &&
            x.getAttribute("pluginID") === "51192" &&
            x
              .querySelector("plugin_output")
              .firstChild.textContent.indexOf("unknown") > -1,
          expired:
            x.hasAttribute("pluginID") &&
            x.getAttribute("pluginID") === "51192" &&
            x
              .querySelector("plugin_output")
              .firstChild.textContent.indexOf("expired") > -1,
        };
      })
      .filter((x) => Object.values(x).some((x) => x === true))
      .forEach((x) => {
        if (issueContext.has(x.name)) {
          Object.keys(issueContext.get(x.name)).forEach(
            (key) =>
              (issueContext.get(x.name)[key] =
                issueContext.get(x.name)[key] || x[key])
          );
        } else {
          issueContext.set(x.name, x);
        }
      });
      return issueContext;
  getAffectedSystems: |
    return [...issueContext]
      .map((x) => x[1])
      .map((x) =>
        issueGeneration.nessus.helpers.getHostNameFromReportHost(
          x.reportItem.parentNode
        )
      );
  getPlaceholderContent: |
    return [
      "| Service | Weak Private Key | Weak Hashing Algorithm | Not Signed by Trusted CA | Certificate Expired |",
      "| -- | -- | -- | -- | -- |",
      [
        ...[...issueContext]
          .map((x) => x[1])
          .map(
            (x) =>
              `| ${x.name} | ${x.weakKey ? "X" : ""} |  ${x.weakHash ? "X" : ""} |  ${x.untrusted ? "X" : ""} |  ${x.expired ? "X" : ""} |`
          ),
      ].join("\n"),
    ].join("\n");
---
### Certificados Digitales Inseguros
El certificado{s SSL proporcionados por los servicios indicados a continuación son||s SSL proporcionado por el servicio indicado a continuación es} inseguro{s||}. La siguiente tabla muestra las vulnerabilidades asociadas.

{==PLACEHOLDER==}

| Service | Weak Private Key | Weak Hashing Algorithm | Not Signed by Trusted CA | Certificate Expired |
| 1.2.3.4:995 | | | | |
| https://example.org | | | | |
#### Impacto: Medio
{==IF_EITHER_WEAK==} Un atacante podría derivar la clave privada utilizada para producir {estos certificados||este certificado} con el fin de suplantar el servicio{||s}.
{==IF_SIGNED_OR_EXPIRED==} Los usuarios encontrarán advertencias de certificado al acceder a {estos servicios||este servicio}. La exposición prolongada a advertencias de certificado puede llevar a los usuarios a ignorar advertencias legítimas, por ejemplo si un atacante estuviera realizando un ataque de man-in-the-middle con un certificado falsificado.
#### Probabilidad: Bajo
{==IF_EITHER_WEAK==} Derivar la clave privada requeriría recursos computacionales significativos. Un atacante determinado podría construir un certificado SSL aparentemente válido; sin embargo, aún necesitaría realizar un ataque de man-in-the-middle para utilizarlo.
{==IF_SIGNED_OR_EXPIRED==} Un atacante tendría que realizar un ataque de man-in-the-middle con un certificado falsificado para explotar los problemas de confianza del certificado.
#### Recomendación
{==IF_EITHER_WEAK==} Se recomienda asegurarse de que los certificados SSL sean generados de forma segura utilizando una clave de al menos 2048 bits de longitud y un algoritmo de hash seguro como SHA256.
{==IF_SIGNED_OR_EXPIRED==} Se recomienda asegurarse de que todos los servicios utilicen certificados digitales válidos y firmados por una autoridad certificadora de confianza.

Se recomienda reemplazar el certificado afectado{s con certificados que cumplan|| con uno que cumpla} con las mejores prácticas de la industria, como se describe en el siguiente artículo:

[https://github.com/ssllabs/research/wiki/SSL-and-TLS-Deployment-Best-Practices]()
