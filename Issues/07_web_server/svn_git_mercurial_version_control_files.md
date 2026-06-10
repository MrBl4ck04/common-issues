---
category: "APP-CNF"
cvss: "5.3"
report_on_external_network_test: true
---
### Archivos de Control de Versiones SVN/Git/Mercurial
Los archivos del sistema de control de versiones {==SVN==} revelan información del sistema como nombres de usuario, nombres de archivos y directorios. Además de los archivos encontrados a continuación, pueden existir archivos en otras carpetas. {==Cada uno de los directorios listados también tiene archivos SVN en todos sus subdirectorios.==}

{==LIST==}

```
{==EXAMPLE==}
```
#### Impacto: Bajo
Se expone información útil para un atacante. Los archivos y carpetas pueden explorarse utilizando los archivos {==SVN==} para buscar archivos de configuración o páginas que puedan no tener un control de acceso suficiente.
#### Probabilidad: Medio
Estos archivos son fáciles de encontrar manualmente o utilizando una herramienta de escaneo de sitios web.
#### Recomendación
Eliminar los archivos {==SVN==} del sitio web de producción.
