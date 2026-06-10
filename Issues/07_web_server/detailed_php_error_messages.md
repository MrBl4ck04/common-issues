---
category: "APP-CNF"
cvss: "5.3"
---
### Mensajes de Error PHP Detallados
{Los sitios web afectados||El sitio web afectado} {muestran||muestra} la configuración predeterminada para aplicaciones PHP, donde se envían mensajes de error detallados al navegador del cliente. Generalmente, estos mensajes proporcionan información útil del sistema si un atacante puede forzar un error, como se muestra a continuación:

{==https://link==}
```
{==ERROR==}
```
#### Impacto: Bajo
Se revela información del sistema.
#### Probabilidad: Medio
Un atacante deberá intentar manualmente generar mensajes de error modificando campos o, alternativamente, rastrear {los sitios web||el sitio web} y utilizar alguna de las numerosas herramientas gratuitas disponibles para realizar fuzzing en los campos {de los sitios web||del sitio web}.
#### Recomendación
Cambiar los siguientes parámetros en el archivo "php.ini" para que los mensajes de error no se muestren.

```
display_errors = Off
display_startup_errors = Off
```
