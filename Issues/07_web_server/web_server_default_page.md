---
category: "APP-CNF"
cvss: "5.3"
generation:
  getIssueContext: |
    return issueGeneration.nessus.helpers
      .getReportItemsForPluginIds("11422")
      .map((x) => ({
        ...x,
        server: x.reportItem
          .querySelector("plugin_output")
          .textContent.replace(
            /\nThe default welcome page is from (.*).\n/,
            "$1"
          ),
      }));
  getAffectedSystems: |
    return [...new Set(issueContext.map((x) => x.hostName))].sort((a, b) =>
      a.localeCompare(b)
    );
  getPlaceholderContent: |
    let groupedIssueContext = issueGeneration.helpers.groupObjectArrayByKey(
      issueContext,
      "server"
    );
    return Object.keys(groupedIssueContext)
      .sort((a, b) => a.localeCompare(b))
      .map(
        (x) =>
          `The following web servers display the default page for ${x}:\n\n${groupedIssueContext[
            x
          ]
            .map((x) => `* <${x.serviceName}>`)
            .sort((a, b) => a.localeCompare(b))
            .join("\n")}`
      )
      .join("\n\n");
---
### Página Predeterminada del Servidor Web
{Los servidores web a continuación muestran páginas predeterminadas||El servidor web en la URL muestra una página predeterminada}.

{==PLACEHOLDER==}
#### Impacto: Bajo
Esto indica que {los servidores web no han||el servidor web no ha} sido reforzado.
#### Probabilidad: Medio
Esto se revela navegando a {las raíces||la raíz} del sitio web en un navegador web.
#### Recomendación
Eliminar {las páginas predeterminadas||la página predeterminada} y reemplazar{las||la} con una redirección. Eliminar cualquier otro servicio y página innecesarios.
