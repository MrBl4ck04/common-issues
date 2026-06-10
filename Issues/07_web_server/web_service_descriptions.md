---
category: "APP-CNF"
cvss: "5.3"
---
### Descripciones de Servicios Web
Un atacante puede ver las descripciones de los servicios web en {las siguientes URLs||la siguiente URL}.

http://{==URL==}

Esta URL lista y describe las siguientes operaciones del servicio web:

 * {==Operation1==}
 * {==Operation2==}
#### Impacto: Bajo
Un atacante puede ver información del sistema e intentar operaciones del sistema.
#### Probabilidad: Medio
Este servicio web puede descubrirse utilizando una herramienta de rastreo web o navegando manualmente por el sitio con una herramienta de proxy web local.
#### Recomendación
Eliminar las descripciones del archivo ASMX agregando la siguiente línea al archivo "web.config":

```
<webServices>
  <protocols>
    <remove name="Documentation" />
```
