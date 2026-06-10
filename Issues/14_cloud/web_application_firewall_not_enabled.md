---
category: "NET"
cvss: "N/A"
---
### Firewall de Aplicaciones Web No Habilitado
{==OPTION AWS==} La revisión de la configuración de AWS WAF reveló que las protecciones contra vulnerabilidades comunes de aplicaciones web, como ataques de cross-site scripting e inyección SQL, no han sido configuradas.

{==OPTION GCP==} La revisión de la configuración de Google Armour WAF reveló que las protecciones contra vulnerabilidades comunes de aplicaciones web, como ataques de cross-site scripting e inyección SQL, no han sido configuradas.

{==OPTION AZURE==} La revisión de la configuración de Azure reveló que las protecciones contra vulnerabilidades comunes de aplicaciones web, como ataques de cross-site scripting e inyección SQL, no han sido configuradas.

{==[SCREENSHOTS]==}
#### Impacto: Medio
Deshabilitar la protección WAF podría dejar las aplicaciones web y servidores vulnerables a fallos comunes de aplicaciones web. Esto podría permitir a un atacante comprometer la confidencialidad, integridad y disponibilidad de los datos en la aplicación web y potencialmente comprometer el servidor de alojamiento.
#### Probabilidad: Bajo
La aplicación web alojada necesitaría ser vulnerable a fallos comunes de aplicaciones web para que este problema represente un riesgo significativo para {==CLIENT==}{==OPTION==} (véase la sección XREF). Además, {==CLIENT==} indica que se realizan regularmente pruebas de penetración externas y de aplicaciones web.
#### Recomendación
{==OPTION AWS==} Se recomienda habilitar las protecciones de AWS WAF para mejorar la seguridad de las aplicaciones web que se ejecutan en las instancias de AWS. Consulte el siguiente enlace para obtener más información:

https://aws.amazon.com/waf/

{==OPTION GCP==} Se recomienda habilitar las protecciones de Google Armour WAF para mejorar la seguridad de las aplicaciones web que se ejecutan en las instancias de Google Cloud Platform. Consulte el siguiente enlace para obtener más información:

[https://cloud.google.com/armor/](https://cloud.google.com/armor/)

{==OPTION AZURE==} Se recomienda habilitar Azure Application Gateway para mejorar la seguridad de las aplicaciones web que se ejecutan en las instancias de Azure. Consulte el siguiente enlace para obtener más información:

[https://azure.microsoft.com/en-us/services/application-gateway/](https://azure.microsoft.com/en-us/services/application-gateway/)

{==OPTION ANY==} Tenga en cuenta que esta es una posible solución y puede ser un falso positivo si ya se utiliza otro servicio de terceros, como el Firewall de Aplicaciones Web de Cloudflare. Consulte el siguiente enlace para obtener más información:

[https://www.cloudflare.com/en-gb/waf/](https://www.cloudflare.com/en-gb/waf/)
