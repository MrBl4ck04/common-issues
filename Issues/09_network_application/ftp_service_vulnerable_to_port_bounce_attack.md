---
category: "CNF"
cvss: "7.2"
---
### Servicio FTP Vulnerable a Ataque de Rebote de Puerto
El{||Los} servicio{s||} de Protocolo de Transferencia de Archivos (FTP) en el{||los} servidor{es||} afectado{s||} {es||son} vulnerable{||s} a un ataque de rebote PORT de FTP.

Esto significa que un atacante puede lanzar un escaneo de puertos desde {este||estos} host{||s}.
#### Impacto: Bajo
Un atacante podría utilizar {este||estos} host{||s} para realizar reconocimiento sobre objetivos internos y remotos, y el origen de los sondeos parecería provenir del servidor FTP objetivo.
#### Probabilidad: Medio
Esta vulnerabilidad es ampliamente conocida, fácilmente explotable y probablemente será detectada por la mayoría de los escáneres de vulnerabilidades automatizados.
#### Recomendación
Se recomienda considerar la eliminación del{||los} servicio{s||} FTP si no {es||son} necesario{||s}. De lo contrario, contacte al proveedor para obtener un parche para este problema. El siguiente artículo ofrece más información sobre esta vulnerabilidad, así como posibles soluciones alternativas y correcciones:

[https://www.cert.org/historical/advisories/CA-1997-27.cfm]()
