---
category: "UPD"
cvss: "N/A"
generation:
  getIssueContext: |
    return [
      ...new Set(
        window.issueGeneration.trivy.context.filter(
          (x) =>
            x.ArtifactType === "container_image" &&
            x.Metadata &&
            x.Metadata.OS &&
            x.Metadata.OS.EOSL &&
            x.Metadata.OS.EOSL === true
        )
      ),
    ].sort((a, b) => a.ArtifactName.localeCompare(b.ArtifactName));
  getAffectedSystems: |
    return issueContext.map((x) => x.ArtifactName);
  getPlaceholderContent: |
    return [
      "|Image|Operating System|Version|",
      "|--|--|--|",
      ...issueContext.map(
        (x) => `|${x.ArtifactName}|${x.Metadata.OS.Family}|${x.Metadata.OS.Name}`
      ),
    ].join("\n");
---
### Imágenes de Contenedor Basadas en Sistemas Operativos Sin Soporte
La revisión de las imágenes de contenedor anteriores indica que están basadas en sistemas operativos sin soporte, como se detalla a continuación:

{==PLACEHOLDER==}
#### Impacto: Alto
No se proporcionarán más actualizaciones para {==this/these==} sistema{==s==} operativo{==s==} y el software será cada vez más vulnerable a ataques con el paso del tiempo. {==There are a number of remotely exploitable vulnerabilities in the above operating system versions for which exploit code is publicly available.==}
#### Probabilidad: Bajo
Aunque {==this/these==} sistema{==s==} operativo{==s==} {==is/are==} probablemente objeto de ataques cada vez más frecuentes con el paso del tiempo, los componentes o configuraciones vulnerables necesitarían estar en uso y ser expuestos por la funcionalidad del contenedor para que este problema sea explotable.
#### Recomendación
Se recomienda asegurarse de que las imágenes de contenedor base se actualicen periódicamente. Considerar el uso de análisis de vulnerabilidades de contenedores para identificar componentes obsoletos y vulnerables a lo largo del ciclo de vida del contenedor. Más información sobre el análisis de vulnerabilidades de contenedores está disponible en la{==s==} siguiente{==s==} URL{==s==}:

[https://owasp.org/www-project-devsecops-guideline/latest/02f-Container-Vulnerability-Scanning]()
{==AWS==} [https://docs.aws.amazon.com/AmazonECR/latest/userguide/image-scanning.html]()
{==Azure==} [https://learn.microsoft.com/en-us/azure/container-registry/scan-images-defender]()
{==Docker Hub==} [https://docs.docker.com/docker-hub/repos/manage/vulnerability-scanning]()
