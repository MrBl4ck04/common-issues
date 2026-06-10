---
category: "APP-CNF"
cvss: "3.3"
---
### Almacenamiento en Caché de Contenido Seguro Permitido
El sitio web afectado no cuenta con encabezados que instruyan al navegador a no almacenar en caché el contenido seguro en algunas de sus páginas. La mayoría de las aplicaciones cliente modernas almacenan en caché el contenido seguro por defecto si no se presenta ningún encabezado que lo indique.

{==URLs==}
#### Impacto: Medio
La información sensible de estas páginas podría ser almacenada en caché por una aplicación cliente, como un navegador, lo que podría permitir a un atacante obtener acceso a una copia sin conexión de dicha información.
#### Probabilidad: Bajo
Para explotar esta vulnerabilidad, un atacante necesitaría obtener acceso al equipo del usuario.
#### Recomendación
Se recomienda revisar el contenido de estas páginas y, si contienen información sensible, deshabilitar explícitamente el almacenamiento en caché añadiendo los siguientes encabezados HTTP:

```
Cache-Control: no-cache, no-store, must-revalidate
Pragma: no-cache
```
