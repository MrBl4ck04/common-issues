---
category: "APP-XXE"
cvss: "8.7"
report_on_external_network_test: true
---
### Inyección de Entidades Externas XML (XXE)
La funcionalidad {==FUNCTIONALITY NAME==} del sitio web afectado{s||} es vulnerable a la inyección de entidades externas XML (XXE). Esto se logró inyectando contenido XML malicioso en {==FILES OR DATA OR PARAMETER NAME==} enviado.

{==URL==}
{==OR==}
Campos de página {==RELATIVEURL==} {==LISTOFFIELDS==}

La inyección XXE es un fallo de seguridad bien conocido en aplicaciones web que podría permitir a un atacante realizar los siguientes ataques:

{==DELETE AS APPLICABLE==}
 * Ejecución remota de comandos, permitiendo a un atacante ejecutar comandos del sistema operativo bajo el contexto del servidor web;
 * Inclusión de archivos locales, permitiendo a un atacante leer archivos arbitrarios del sistema de archivos para obtener información sensible, como contraseñas en texto plano en cadenas de conexión;
 * Falsificación de solicitudes del lado del servidor (SSRF), permitiendo a un atacante forzar al servidor web a enviar solicitudes a servicios y sistemas alojados internamente;
 * Escaneo de puertos, permitiendo a un atacante realizar un escaneo remoto de puertos contra la red interna o hosts de terceros;
 * Denegación de servicio, abrumando el analizador XML con documentos muy grandes, un atacante podría colapsar el servidor web haciendo que la aplicación no esté disponible para los usuarios legítimos.

{==AMEND POC AS APPROPRIATE==}
Fue posible explotar esta vulnerabilidad para instruir al servidor web a enviar el contenido del archivo "{==FILE==}" a un servidor bajo control de Dionach, como se puede ver en el siguiente ejemplo de prueba de concepto.

Los siguientes datos XML maliciosos fueron utilizados para instruir al sitio web a leer el contenido del archivo "{==FILE==}" y almacenarlo en el parámetro "file". El XML inyectado también instruye al sitio web a recuperar y procesar un archivo de Definición de Tipo de Documento (DTD) externo alojado en un servidor externo bajo control de Dionach:

```
{==iNJECTED xml==}
```

El archivo DTD externo se muestra a continuación. El archivo instruye al servidor a enviar el contenido del archivo leído, en este caso "{==FILE==}", a un servidor bajo control de Dionach mediante una solicitud HTTP GET:


{==DTD File Name==}
```
{==EXTERNAL DTD FILE==}
```

La inspección de los registros de acceso web del servidor de Dionach muestra las solicitudes realizadas por la aplicación y el contenido del archivo leído, como se muestra a continuación:

{==screenshot or OUTPUT IN CODIFY BOX==}

El contenido decodificado del archivo "{==FILE==}" se muestra a continuación:

```
{==DECODED FILE CONTENT==}
```

Puede encontrar más información sobre la inyección XML en los siguientes enlaces de OWASP:

[https://owasp.org/www-community/vulnerabilities/XML_External_Entity_(XXE)_Processing]()
[https://owasp.org/index.php/Testing_for_XML_Injection_(OTG-INPVAL-008)]()
[https://owasp.org/www-pdf-archive/XML_Exteral_Entity_Attack.pdf]()
#### Impacto: Alto
Un usuario autenticado podría potencialmente realizar ataques de inyección XML que le permitirían {==DELETE AS APPLICABLE==} leer datos sensibles del servidor, ejecutar comandos arbitrarios en el servidor, interactuar con servidores internos no expuestos en Internet, lanzar escaneos de puertos contra la red interna, usar los servidores de {==CLIENTNAME==} para lanzar escaneos de puertos contra terceros externos, o causar una denegación de servicio dejando el sitio web{s||} no disponible para los usuarios legítimos.
#### Probabilidad: Medio
Este es un fallo bien conocido y la documentación que describe esta técnica está disponible públicamente. {==OPTION==}Un atacante necesitaría estar autenticado para explotar este problema.
#### Recomendación
Se recomienda garantizar que el analizador XML no resuelva ni lea entidades externas ni archivos DTD. Consulte también los siguientes artículos de OWASP {==OPTION==}y Microsoft para más información:

[https://cheatsheetseries.owasp.org/cheatsheets/XML_External_Entity_Prevention_Cheat_Sheet.html]()
[https://cheatsheetseries.owasp.org/cheatsheets/XML_Security_Cheat_Sheet.html]()
{==OPTION==} [https://docs.microsoft.com/en-us/archive/msdn-magazine/2009/november/xml-denial-of-service-attacks-and-defenses]()
