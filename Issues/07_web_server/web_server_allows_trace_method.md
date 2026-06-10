---
category: "APP-CNF"
cvss: "5.3"
generation:
  getIssueContext: |
    return issueGeneration.nessus.helpers.getReportItemsForPluginIds("11213");
  getAffectedSystems: |
    return [...new Set(issueContext.map((x) => x.hostName))].sort((a, b) =>
      a.localeCompare(b)
    );
---
### El Servidor Web Permite el Método TRACE
{Los servidores web afectados||El servidor web afectado} {permiten||permite} el método HTTP TRACE. TRACE se utiliza típicamente para depurar conexiones del servidor web. Al recibir un comando TRACE, el servidor web devuelve lo que se le envía. La información de cabeceras HTTP devuelta puede incluir potencialmente información sensible como credenciales o cookies de sesión. Muchos servidores web tienen el método TRACE habilitado por defecto.

{==HOSTS==}

La siguiente página de OWASP contiene más información sobre la explotación del método TRACE:

[https://owasp.org/www-community/attacks/Cross_Site_Tracing]()

Nótese que la mayoría de los navegadores modernos bloquearán las solicitudes TRACE.
#### Impacto: Medio
Es posible construir scripts para emitir comandos TRACE y luego reenviar la información devuelta a un destino bajo el control de un atacante.
#### Probabilidad: Bajo
Esto probablemente requeriría un atacante con conocimientos avanzados, un elemento de ingeniería social y frecuentemente otras vulnerabilidades para ser explotado con éxito. Además, las víctimas tendrían que usar navegadores desactualizados.
#### Recomendación
El método HTTP TRACE debe ser deshabilitado. {==OPTION==} Esto puede hacerse eliminando TRACE del mapeo en el Administrador de Servicios de Internet. URLScan también puede configurarse para permitir únicamente ciertos verbos HTTP, como GET, HEAD y POST. {==OPTION==} Para Apache, agregar la siguiente línea al archivo "httpd.conf":

```
TraceEnable off
```
