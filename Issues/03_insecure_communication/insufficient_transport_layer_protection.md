---
category: "{==APP-CRY/CRY==}"
cvss: "5.3"
generation:
  getIssueContext: |
    let issueContext = new Map();
    [...issueGeneration.nessus.context.querySelectorAll("ReportItem")]
      .map((x) => {
        return {
          name: issueGeneration.nessus.helpers.getServiceNameFromReportItem(x),
          reportItem: x,
          sslv2:
            x.hasAttribute("pluginID") &&
            x.getAttribute("pluginID") === "56984" &&
            x
              .querySelector("plugin_output")
              .firstChild.textContent.indexOf("SSLv2") > -1,
          sslv3:
            x.hasAttribute("pluginID") &&
            x.getAttribute("pluginID") === "56984" &&
            x
              .querySelector("plugin_output")
              .firstChild.textContent.indexOf("SSLv3") > -1,
          tlsv10:
            x.hasAttribute("pluginID") &&
            x.getAttribute("pluginID") === "56984" &&
            x
              .querySelector("plugin_output")
              .firstChild.textContent.indexOf("TLSv1.0") > -1,
          tlsv11:
            x.hasAttribute("pluginID") &&
            x.getAttribute("pluginID") === "56984" &&
            x
              .querySelector("plugin_output")
              .firstChild.textContent.indexOf("TLSv1.1") > -1,
          cbc:
            x.hasAttribute("pluginID") &&
            x.getAttribute("pluginID") === "70544" &&
            (x
              .querySelector("plugin_output")
              .firstChild.textContent.indexOf("Low Strength Ciphers") > -1 ||
            x
              .querySelector("plugin_output")
              .firstChild.textContent.indexOf("Medium Strength Ciphers") > -1),
          rc4: x.hasAttribute("pluginID") && x.getAttribute("pluginID") === "65821",
          dhe: x.hasAttribute("pluginID") && x.getAttribute("pluginID") === "83875",
          export:
            x.hasAttribute("pluginID") && x.getAttribute("pluginID") === "81606",
          anon:
            x.hasAttribute("pluginID") && x.getAttribute("pluginID") === "31705",
          null:
            x.hasAttribute("pluginID") && x.getAttribute("pluginID") === "66848",
          compression:
            x.hasAttribute("pluginID") && x.getAttribute("pluginID") === "62565",
          gzip: false, // todo
          deflate: false, // todo
          fallbackscsv: false, // todo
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
      "| Service | SSL 2.0 | SSL 3.0 | TLS 1.0 | TLS 1.1 | CBC | RC4 | Weak DHE | Export | Anonymous | Null | Compression | gzip | Deflate | Fallback SCSV |",
      "| -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- |",
      [
        ...[...issueContext]
          .map((x) => x[1])
          .map(
            (x) =>
              `| ${x.name} | ${x.sslv2 ? "X" : ""} | ${x.sslv3 ? "X" : ""} | ${
                x.tlsv10 ? "X" : ""
              } | ${x.tlsv11 ? "X" : ""} | ${x.cbc ? "X" : ""} | ${
                x.rc4 ? "X" : ""
              } | ${x.dhe ? "X" : ""} | ${x.export ? "X" : ""} | ${
                x.anon ? "X" : ""
              } | ${x.null ? "X" : ""} | ${x.compression ? "X" : ""} | TODO | TODO | TODO |`
          ),
      ].join("\n"),
    ].join("\n");
---
### Protección Insuficiente en la Capa de Transporte
El servicio{s indicados a continuación proporcionan|| indicado a continuación proporciona} protección insuficiente en la capa de transporte. Como resultado, un atacante puede potencialmente interceptar y descifrar datos. Las cruces en la tabla siguiente indican cada debilidad de seguridad, divididas por protocolo inseguro, conjunto de cifrado y configuración del servicio:

{==PLACEHOLDER==}

{==Format the text direction of the headers to vertical, so that the words start at the bottom of the cell and end at the top - Also, leave the SERVICES header in the standard direction==}
{==To do this just highilght the cells, right-click, text direction...==}
| Service | SSL 2.0 | SSL 3.0 | TLS 1.0 | TLS 1.1 | Weak CBC | RC4 | Weak DHE |Export | Anonymous | Null | Compression Enabled | GZIP | Deflate | Fallback SCSV Not Supported |
| 1.2.3.4:995 | | | | | | | | | | | | | | |
| https://example.org | | | | | | | | | | | | | | |

{==Complete the table using the references below, depending on the supported protocols, ciphers, and server configuration==}
SSL 2.0       = SSL2.0 SUPPORTED
SSL 3.0       = SSL3.0 SUPPORTED
TLS 1.0       = TLS1.0 SUPPORTED
TLS 1.1       = TLS1.1 SUPPORTED
Weak CBC      = TLS and 64-bit _CBC_ cipher or Any cipher with _DES-CBC3_
RC4           = Any cipher with _RC4_
Weak DHE      = DHE key s <= 1024 bits
Export        = Any cipher with _DHE_EXPORT_ or _RSA_EXPORT_
Anonymous     = Any cipher with _ANON_
Null          = Any cipher with _NULL_
Compression   = TLS and compression enabled
GZIP          = HTTPS and GZIP
Deflate       = HTTPS and deflate
Fallback SCSV = TLS_FALLBACK_SCSV_NOT_SUPPORTED {==OPTION: DO NOT REPORT FOR IIS or ONLY WHEN TLSv1.2 IS SUPPORTED==}

{==OPTION==} Tenga en cuenta que aplicar cifrados fuertes en algunos servidores SMTP podría resultar en el uso de comunicación en texto plano porque los servidores no admiten las características de seguridad requeridas, como se indica en el siguiente RFC:

[https://datatracker.ietf.org/doc/html/rfc7672#section-8.2]()

{==OPTION==} Tenga en cuenta que los principales navegadores, incluyendo Chrome, Firefox, Edge y Safari, han dejado de dar soporte a TLS 1.0 y TLS 1.1. Consulte el siguiente artículo para obtener más información:

[https://hacks.mozilla.org/2020/02/its-the-boot-for-tls-1-0-and-tls-1-1]()
#### Impacto: Medio
Podría ser posible descifrar tráfico sensible enviado hacia o recibido desde {estos servicios||este servicio}. {==OPTION==} PCI DSS 4.0 no permite el uso de SSL, TLS 1.0 o TLS 1.1 a menos que se implementen controles adicionales para mitigar las vulnerabilidades asociadas.
#### Probabilidad: Bajo
{Estas configuraciones||Esta configuración} serían muy difíciles de explotar. Un atacante debe estar en la misma red que la víctima y realizar un ataque de man-in-the-middle.
#### Recomendación
Se recomienda revisar el servicio afectado{s y alinear su|| y alinear su} configuración con las mejores prácticas de la industria, como se describe en el siguiente artículo:

[https://github.com/ssllabs/research/wiki/SSL-and-TLS-Deployment-Best-Practices]()

{==OPTIONIIS==} La siguiente URL puede utilizarse para generar la configuración TLS recomendada para servidores IIS:

[https://learn.microsoft.com/en-us/dotnet/framework/network-programming/tls]()

{==OPTIONOtherServer==} La siguiente URL puede utilizarse para generar la configuración TLS recomendada para diversos servidores web:

[https://ssl-config.mozilla.org]()

{==OPTIONAzure==} Utilice las opciones de cifrado de Azure para configurar únicamente TLS 1.2 en adelante. Consulte la siguiente URL para más detalles:

[https://azure.github.io/AppService/2018/06/13/TLS-Configuration-now-fixed-to-block-1.0.html]()
