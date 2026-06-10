---
category: "APP-CNF"
cvss: "5.3"
---
### Mensajes de Error IIS Detallados
{Los sitios web afectados||El sitio web afectado} {muestran||muestra} mensajes de error IIS detallados que revelan código de la aplicación y rutas del sistema, como se muestra a continuación:

{==https://link==}
```
{==ERROR==}
```
#### Impacto: Bajo
Se expone información innecesaria del sistema. Aunque de forma aislada esta información puede no ser significativa, la acumulación de información sobre sistemas internos e infraestructura de red puede ayudar a un atacante a formular una estrategia de ataque.
#### Probabilidad: Medio
Es relativamente sencillo generar un error, por ejemplo solicitando una página web inexistente.
#### Recomendación
Para sitios web en IIS, modificar la sección "httpErrors" en el archivo "web.config" de la aplicación para que los mensajes de error detallados no se muestren de forma remota. Consultar el enlace de referencia a continuación para más información.

```
<configuration>
  <system.webServer>
    <httpErrors errorMode="DetailedLocalOnly" />
  system.webServer>
</configuration>

```

Consultar el siguiente artículo para más información:

[https://docs.microsoft.com/en-gb/iis/configuration/system.webServer/httpErrors/]()
