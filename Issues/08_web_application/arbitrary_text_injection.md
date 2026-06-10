---
category: "APP-INJ"
cvss: "6.1"
report_on_external_network_test: true
---
### Inyección de Texto Arbitrario
{Los sitios web afectados permiten||El sitio web afectado permite} que se envíe texto arbitrario a la aplicación a través de la URL, el cual luego se refleja en la respuesta del servidor web. Un atacante podría aprovechar esta vulnerabilidad creando un enlace, como el que se muestra a continuación, con su propio mensaje. El texto resultante aparecería como si hubiera sido generado por la aplicación de confianza, y no por el atacante.

{== URL with custom message visible (URL + phone number) ==}

Tenga en cuenta que un atacante podría enmascarar el enlace manipulado anterior, por ejemplo como un hipervínculo:

{== URL with custom message embedded ==}
#### Impacto: Medio
Un atacante podría explotar este problema para recolectar información sensible de los usuarios mediante ingeniería social, o para engañar a los usuarios para que instalen software malicioso en sus computadoras.
#### Probabilidad: Bajo
Identificar y explotar esta vulnerabilidad es sencillo; sin embargo, se requeriría un elemento de ingeniería social para que este ataque tenga éxito. Además, dado que no se pueden inyectar enlaces clicables en la página, la víctima tendría que realizar acciones adicionales, como {==llamar al número proporcionado o copiar y pegar la URL para visitar el sitio web malicioso==}.
#### Recomendación
Se recomienda asegurar que la información proporcionada por el usuario no se refleje en la página. {==OPTION==} Considerar mostrar mensajes de error basados en identificadores únicos, como GUID, que sean validados apropiadamente mediante scripts del lado del servidor.

{==OPTION ASP.NET==} Puede encontrarse más información sobre el manejo de errores en ASP.NET en el siguiente artículo:

[https://learn.microsoft.com/en-us/aspnet/web-forms/overview/getting-started/getting-started-with-aspnet-45-web-forms/aspnet-error-handling]()
