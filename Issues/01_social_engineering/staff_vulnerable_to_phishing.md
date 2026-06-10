---
category: "PRC"
cvss: "8"
---
### Personal Vulnerable a Phishing
El personal de {==CLIENTNAME==} fue objeto de múltiples ataques de phishing por parte de Dionach, utilizando direcciones de correo electrónico obtenidas mediante búsquedas en recursos de información pública, como Google y Bing, sitios web de {==CLIENTNAME==} y servicios de redes sociales como Facebook y LinkedIn.

{==OPTION==} Cabe señalar que, para mejorar las pruebas, {==CLIENTNAME==} también proporcionó a Dionach una lista de direcciones de correo electrónico. Esta fue utilizada en adición a los correos recopilados durante el proceso de reconocimiento inicial.

Se enviaron correos de phishing especialmente diseñados a todas las direcciones de correo recopiladas. A continuación se muestra un ejemplo del estilo de correos enviados.

{==PHISHING EMAIL==}

Cada correo contenía un hipervínculo que apuntaba a un servidor bajo el control de Dionach, que al ser visitado ejecutaba JavaScript del lado del cliente con el propósito de identificar de forma única al usuario y recopilar información sobre su estación de trabajo.

Los correos de phishing iniciales fueron enviados a {==NUMBER==} direcciones de correo de {==CLIENTNAME==}. Dionach recibió {==NUMBER==} clics exitosos, provenientes de {==NUMBER==} ({==PERCENT==}%) fuentes únicas; {==OPTION==} muchas de las respuestas fueron de usuarios que intentaron acceder a los hipervínculos múltiples veces. A continuación se muestra un ejemplo de la información obtenida, {==OPTION==} mientras que un desglose detallado del comportamiento de clics se muestra en el Apéndice {==B==}. Cabe señalar que el sitio web fue dado de baja al finalizar las pruebas, por lo que las visitas posteriores no serán registradas.

Email Address
***.*******@{==CLIENTDOMAIN==}
Date
{==DAY==} {==DATE==} {==TIME==}
IP Address
{==SOURCEIP==}
User Agent
{==FULL USERAGENT==}
Browser
{==BROWSER FULLNAME AND VERSION==}
Operating System
{==BUILD AND VERSION==}
Cookies Enabled
{==TRUE/FALSE==}
System Language
{==en-GB==}
User Language
{==en-GB==}
Flash Enabled
{==YES/NO==}
#### Impacto: Alto
Mediante el envío de un correo cuidadosamente diseñado, un atacante podría potencialmente manipular mediante ingeniería social a un empleado de {==CLIENTNAME==} para que ejecute código malicioso en su equipo local o divulgue información sensible. Esto podría utilizarse para lanzar otros ataques u obtener mayor acceso a sistemas internos.
#### Probabilidad: Medio
El phishing es un vector de ataque popular para comprometer redes {==corporativas==}, y las medidas técnicas pueden ser superadas por un atacante suficientemente determinado. Se han reportado numerosos casos de alto perfil en los que organizaciones o individuos fueron atacados con éxito utilizando este método.
#### Recomendación
Se recomienda que {==CLIENTNAME==} implemente formación periódica en concienciación sobre seguridad de la información para todos los empleados. Se debe hacer especial énfasis en la defensa contra ataques de ingeniería social y phishing. Se sugiere implementar un sistema de reporte de incidentes e instruir al personal de {==CLIENTNAME==} para que reporte cualquier correo electrónico o llamada telefónica sospechosa.
