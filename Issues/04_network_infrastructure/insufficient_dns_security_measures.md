---
category: "CNF"
cvss: "N/A"
---
### Medidas de Seguridad DNS Insuficientes
Las siguientes protecciones DNS no estaban implementadas en el dominio{s||} afectado{s||} y podrían añadirse para mejorar la seguridad:

* Domain Name System Security Extensions (DNSSEC)
* Registro de Autorización de Autoridad de Certificación (CAA)

{==OPTION DNSSEC==} DNSSEC es una función del Sistema de Nombres de Dominio que garantiza la integridad de las respuestas obtenidas de un servidor DNS y asegura que no hayan sido manipuladas.

{==OPTION CAA==} La implementación de un registro CAA debería limitar qué Autoridades de Certificación pueden emitir certificados para el dominio a las mencionadas en el registro. Esto proporciona protecciones adicionales frente a Autoridades de Certificación potencialmente comprometidas, o emisiones incorrectas accidentales debidas a errores internos o externos.
#### Impacto: Medio
Sin estas protecciones implementadas, podría ser posible que un atacante modifique las solicitudes DNS en tránsito, o potencialmente obtenga un certificado firmado por cualquier Autoridad de Certificación de confianza.
#### Probabilidad: Bajo
Un atacante necesitaría haber comprometido otros servicios de infraestructura DNS, haberse posicionado para realizar un ataque de man-in-the-middle, o haber explotado vulnerabilidades en el servidor web que lleven a la ejecución remota de código para explotar cualquiera de estas debilidades.
#### Recomendación
La implementación de DNSSEC es un proceso de dos pasos. Se debe garantizar que el servidor DNS relevante pueda servir registros especiales para claves públicas, firmas y otros registros para autenticar el contenido de las zonas. El registro del dominio de nivel superior debe tener un registro "DS" que autentique un registro DNSKEY en la zona; esto requiere activar DNSSEC con el registrador de dominio. Muchos registradores de dominio que ofrecen servicios DNS proporcionarán DNSSEC como opción, con mayor probabilidad en el panel de control de servicios. Para obtener información sobre la implementación de DNSSEC en un sistema alojado de forma propia, consulte la documentación correspondiente al software en uso.

De manera similar, un registro CAA puede añadirse a través del panel de control del proveedor DNS, o agregando una entrada manualmente en la configuración de los servidores DNS.

Para obtener más información sobre DNSSEC y los registros CAA, consulte las siguientes URLs:

{==OPTION DNSSEC==} [https://www.icann.org/resources/pages/dnssec-what-is-it-why-important-2019-03-05-en]()
{==OPTION CAA==} [https://letsencrypt.org/docs/caa/]()
