---
category: "APP-CNF"
cvss: "6.6"
comment: |
  This issue is intended for traditional shared hosts, where each user is given limited shell access or code execution on the same host (e.g. GeoCities). This will likely be seen where the site is hosted by the developer or where multi-tenant hosting control panels are in use (e.g. cPanel). It should not be reported when all sites belong to the same organisation or when a reverse proxy is in use. It is extremely unlikely this issue is relevant for SaaS/PaaS, such as AWS, Azure, Cloudflare, etc.
---
### Sitios Web en Alojamiento Compartido
El{||Los} sitio{||s} web afectado{||s} {está||están} alojado{||s} en un servidor de alojamiento compartido proporcionado por {==HOST COMPANY==}. Un gran número de otros sitios web también están alojados en el mismo servidor, como se muestra en el escaneo de puertos en el apéndice {==B==}.

{==URLS==}
#### Impacto: Medio
Una vulnerabilidad en, o un administrador malicioso de, uno de los otros sitios web alojados en el mismo servidor podría resultar en el compromiso del servidor compartido y en el acceso no autorizado al sitio web y los datos de {==CLIENTNAME==}. Adicionalmente, dado que el servidor está fuera del control de {==CLIENTNAME==}, prevenir, remediar o responder a los problemas de seguridad pasa a ser responsabilidad del proveedor de alojamiento.
#### Probabilidad: Medio
El entorno de alojamiento compartido incluye un gran número de aplicaciones web, cualquiera de las cuales podría tener vulnerabilidades graves que lleven al compromiso del sitio web o los datos de {==CLIENTNAME==}. El proveedor de alojamiento puede tener medidas técnicas implementadas para gestionar este riesgo, reduciendo así la probabilidad de explotación de este problema.
#### Recomendación
Se recomienda considerar trasladar el sitio web a alojamiento interno o a un Servidor Privado Virtual (VPS) dedicado. Si esto no es posible, coordinar con el proveedor de alojamiento para asegurarse de que el servidor esté actualizado y configurado de forma segura, y que los sitios web estén suficientemente aislados entre sí.
