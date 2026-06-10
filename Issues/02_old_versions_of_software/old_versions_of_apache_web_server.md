---
category: "UPD"
cvss: "TBC"
---
### Versiones Desactualizadas del Servidor Web Apache
El sistema afectado{s||} puede estar ejecutando versiones desactualizadas del servidor web Apache:

Host
Versión Apache Actual
Última Versión Apache
{==IPorURL==}
{==2.0.48==}
{==2.4.10/2.2.==}29

La versión{es||} específica{s||} observada{s||} durante la prueba puede ser vulnerable a:

{==
 * Ataques de denegación de servicio, incluyendo el bloqueo de nuevas conexiones y el cierre del proceso.
 * Ataques de desbordamiento de búfer (buffer overflow), que permiten la ejecución de código arbitrario.
==}

Puede encontrarse información adicional sobre las posibles vulnerabilidades de seguridad asociadas a versiones anteriores de Apache en la siguiente página:

{==OPTION 2.2==} [https://httpd.apache.org/security/vulnerabilities_22.html]()
{==OPTION 2.4==} [https://httpd.apache.org/security/vulnerabilities_24.html]()

Tenga en cuenta que Dionach no intentó explotar estas vulnerabilidades, ya que la mayoría de los exploits disponibles pueden provocar una denegación de servicio.

{==OPTION==} Tenga en cuenta que el servidor web{||es} puede tener parches retroportados, por lo que este problema podría ser un falso positivo.
#### Impacto: Alto
Un atacante anónimo podría explotar estas vulnerabilidades para {==tomar control del servidor o realizar un ataque de denegación de servicio==}.
#### Probabilidad: Medio
Existen numerosas vulnerabilidades de seguridad documentadas para {cada una de estas versiones||esta versión} de Apache, y hay varios exploits publicados; sin embargo, es más probable que causen una denegación de servicio que un compromiso del sistema.
#### Recomendación
{==CHECK DISTRO - CENTOS/DEBIAN==}? Se recomienda verificar la versión{||es} del servidor web Apache{||s} para asegurarse de que está instalada la última versión segura. Puede encontrarse información adicional en el sitio web del proyecto Apache HTTP Server:

[https://httpd.apache.org]()
