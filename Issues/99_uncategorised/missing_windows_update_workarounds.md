---
category: "N/A"
cvss: "N/A"
generation:
  getIssueContext: |
    return Array.from(issueGeneration.nessus.context.querySelectorAll("ReportItem"))
      .filter(
        (x) =>
          /KB\d+/.exec(x.getAttribute("pluginName")) !== null ||
          /MS\d+-\d+/.exec(x.getAttribute("pluginName"))
      )
      .filter(
        (x) =>
          x.querySelector("plugin_output") &&
          !x
            .querySelector("plugin_output")
            .innerHTML.includes("Installed version") &&
          !x.querySelector("plugin_output").innerHTML.includes("Remote version")
      )
      .map((x) => {
        return {
          hostName: window.issueGeneration.nessus.helpers.getHostNameFromReportHost(
            x.parentNode
          ),
          reportItem: x,
        };
      });
  getAffectedSystems: |
    return [...new Set(issueContext.map((x) => x.hostName))].sort((a, b) =>
      a.localeCompare(b)
    );
  getPlaceholderContent: |
    return [
      "| Host | Patch | Plugin Title |\n| -- | -- | -- |",
      ...issueContext.map(
        (x) =>
          `| ${x.hostName} | ${
            /KB\d+/.exec(x.reportItem.getAttribute("pluginName")) !== null
              ? /KB\d+/.exec(x.reportItem.getAttribute("pluginName"))[0]
              : /MS\d+-\d+/.exec(x.reportItem.getAttribute("pluginName"))[0]
          } |  ${x.reportItem.getAttribute("pluginName")} |`
      ),
    ].join("\n");
---
### Soluciones Alternativas de Windows Update Faltantes
Este es un problema auxiliar generado automáticamente que intenta extraer soluciones alternativas de actualizaciones de Windows faltantes desde Nessus, basado en problemas con títulos que contienen "KB\d+" o "MS\d+-\d+" y que no contienen el texto "Installed version" o "Remote version" en la salida del plugin.

Se recomienda:

- Verificar los problemas marcados. Es posible que sea necesario eliminar los que sean incorrectos o inapropiados, así como agregar los de Nessus que no coincidieron con las reglas anteriores.
- Reportar la tabla según corresponda. Dependiendo de la longitud, esto podría estar en su propio problema de soluciones alternativas faltantes, como un apéndice o como una hoja de cálculo.

Recuerde que Nessus no es muy consistente en cómo reporta los problemas, de ahí la dificultad para generar un buen resultado. Asegúrese de verificar sus resultados.

{==PLACEHOLDER==}
#### Impacto: Bajo
N/A
#### Probabilidad: Bajo
N/A
#### Recomendación
N/A
