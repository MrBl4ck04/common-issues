---
category: "N/A"
cvss: "N/A"
comment: |
  This is a helper issue only. Follow guidance in the description.
generation:
  getIssueContext: |
    return Array.from(issueGeneration.nessus.context.querySelectorAll("ReportItem"))
      .filter((x) => x.querySelector("plugin_output"))
      .filter(
        (x) =>
          x
            .querySelector("plugin_output")
            .innerHTML.toLowerCase().includes("installed version") ||
          x.querySelector("plugin_output").innerHTML.toLowerCase().includes("remote version")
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
      "| Host | Software | Version |\n| -- | -- | -- |",
      ...issueContext.map(
        (x) =>
          `| ${x.hostName} | ${x.reportItem.getAttribute("pluginName")} | ${
            /(?:[Ii]nstalled|[Rr]emote) [Vv]ersion *: *(.*)/.exec(
              x.reportItem.querySelector("plugin_output").innerHTML
            ) !== null
              ? /(?:[Ii]nstalled|[Rr]emote) [Vv]ersion *: *(.*)/.exec(
                  x.reportItem.querySelector("plugin_output").innerHTML
                )[1]
              : x.reportItem.querySelector("plugin_output").innerHTML
          } |`
      ),
    ].join("\n");
---
### Versiones Antiguas de Software
Este es un problema auxiliar generado automáticamente que intenta extraer versiones antiguas de software desde Nessus basándose en problemas que contienen el texto "Installed version" o "Remote version".

Se recomienda:

* Verificar los problemas marcados. Es posible que sea necesario eliminar los que sean incorrectos o inapropiados, así como agregar los de Nessus que no contenían el texto "Installed version" o "Remote version".
* Copiar la tabla a un editor de texto y usar buscar y reemplazar para cambiar los títulos de los problemas a los nombres de software correctos.
* Usar `cat | uniq` o el método preferido para eliminar filas duplicadas.
* Reportar la tabla según corresponda. Dependiendo de la longitud, esto podría estar en su propio problema de versión antigua, como un apéndice o como una hoja de cálculo.

Recuerde que Nessus no es muy consistente en cómo reporta los problemas, de ahí la dificultad para generar un buen resultado. Asegúrese de verificar sus resultados.

{==PLACEHOLDER==}
#### Impacto: Bajo
N/A
#### Probabilidad: Bajo
N/A
#### Recomendación
N/A
