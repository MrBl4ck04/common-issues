---
category: "APP-CNF"
cvss: "5.3"
---
### Mensajes de Error ASP.NET Detallados
{Los sitios web afectados||El sitio web afectado} con ASP.NET {muestran||muestra} mensajes de error detallados que revelan código de la aplicación y rutas del sistema, como se muestra a continuación:

{==https://link==}
```
{==ERROR==}
```
#### Impacto: Bajo
Se expone información innecesaria del sistema. Aunque de forma aislada esta información puede no ser significativa, la acumulación de información sobre sistemas internos e infraestructura de red puede ayudar a un atacante a formular una estrategia de ataque.
#### Probabilidad: Medio
Es relativamente sencillo generar un error, por ejemplo solicitando una página web inexistente.
#### Recomendación
Para aplicaciones ASP.NET, modificar la sección "customErrors" en el archivo "web.config" de la aplicación para que los mensajes de error detallados no se muestren de forma remota.

```
<configuration>
  <system.web>
    <customErrors mode="RemoteOnly"/>
  </system.web>
</configuration>
```

Consultar el siguiente artículo de MSDN para más información:

[https://learn.microsoft.com/en-us/previous-versions/994a1482(v=vs.140)]()
