---
category: "APP-CNF"
cvss: "5.3"
---
### Mensajes de Error ASP Detallados
{Los sitios web afectados||El sitio web afectado} {tienen||tiene} la configuración predeterminada para aplicaciones ASP, donde se envían mensajes de error detallados al navegador del cliente. Generalmente, estos mensajes proporcionan información útil del sistema si un atacante puede forzar un error, como se muestra a continuación:

{==https://link==}
```
{==ERROR==}
```
#### Impacto: Bajo
Se revela información del sistema.
#### Probabilidad: Medio
Un atacante deberá intentar manualmente generar mensajes de error modificando campos o, alternativamente, rastrear el sitio web y utilizar alguna de las numerosas herramientas gratuitas disponibles para realizar fuzzing en los campos del sitio web.
#### Recomendación
Cambiar la configuración en el Administrador de Servicios de Internet para la aplicación ASP, de modo que solo se devuelva un mensaje de error genérico.
