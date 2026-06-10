---
category: "PRC"
cvss: "5.8"
---
### Filtración de Información en Metadatos de Documentos
Los documentos de acceso público, incluyendo muchos indexados por motores de búsqueda como Google o Bing, revelan información interna y potencialmente sensible como parte de sus metadatos. La siguiente información fue extraída de documentos de acceso público mediante la siguiente consulta de Google, así como la navegación por el sitio web:

```
site:{==URL==} (filetype:pdf {==OR filetype:docx etc==})
```

Tipo de Información
Ejemplos
{==Information Type==}
{==Examples==}
#### Impacto: Bajo
Se revela información innecesaria que podría ayudar a un atacante a formular una estrategia de ataque.
#### Probabilidad: Medio
Esta información puede recopilarse fácilmente mediante una consulta cuidadosamente elaborada en Google y examinando los metadatos de los documentos obtenidos.
#### Recomendación
Se recomienda que los metadatos de los documentos publicados sean correctamente saneados antes de su publicación. La mayoría de las aplicaciones de procesamiento de texto ofrecen la posibilidad de hacerlo de forma automática.

Los siguientes enlaces proporcionan más información para productos de Microsoft Office y Adobe:

[https://support.office.com/en-gb/article/remove-hidden-data-and-personal-information-by-inspecting-documents-presentations-or-workbooks-356b7b5d-77af-44fe-a07f-9aa4d085966f]()
[https://helpx.adobe.com/uk/acrobat/using/removing-sensitive-content-pdfs.html]()
