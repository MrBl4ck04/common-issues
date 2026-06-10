---
category: "APP-CNF"
cvss: "5.3"
report_on_external_network_test: true
generation:
  getIssueContext: |
    return issueGeneration.nessus.helpers.getReportItemsForPluginIds("11229");
  getAffectedSystems: |
    return [...new Set(issueContext.map((x) => x.hostName))].sort((a, b) =>
      a.localeCompare(b)
    );
  getPlaceholderContent: |
    return [...new Set(issueContext.map((x) => /.*(http.*)\n/.exec(x.reportItem.querySelector("plugin_output").innerHTML)[1]))]
      .sort((a, b) => a.localeCompare(b))
      .map((x) => `* ${x}`)
      .join("\n");
---
### Página de Información de PHP
{Los sitios web afectados||El sitio web afectado} {tienen||tiene} una página de información de prueba de PHP. Esta revela la versión de PHP y otra información del sistema, como se muestra a continuación:

{==PLACEHOLDER==}
#### Impacto: Bajo
Se muestran la versión de PHP y los módulos instalados, así como información interna como los directorios del servidor. Esta es información muy útil para un atacante.
#### Probabilidad: Medio
Es común que las páginas de información de PHP se denominen {=="phpinfo.php"==} y se almacenen en la {==raíz web==}, por lo que esta página será identificada rápidamente por un atacante mediante inspección manual o herramientas de escaneo automatizadas.
#### Recomendación
Eliminar esta página del sitio web y revisar los procedimientos de control de cambios para garantizar que las páginas de prueba no sean utilizadas ni dejadas en sitios web de producción.
