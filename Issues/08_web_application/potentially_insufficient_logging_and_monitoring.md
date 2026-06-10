---
category: "APP-LOG"
cvss: "N/A"
---
### Registro y Monitoreo Potencialmente Insuficientes
Durante las pruebas se observaron comportamientos que podrían indicar un registro y monitoreo potencialmente insuficientes{==, aunque esto no puede verificarse positivamente desde el punto de vista de una prueba de penetración de aplicaciones web==}. Los detalles se enumeran a continuación{==OPTION==}; sin embargo, se advierte que los puntos siguientes podrían ser falsos positivos, ya que {==CLIENTNAME==} podría contar con controles de registro y monitoreo suficientes dentro de su infraestructura para cubrir todas las áreas relevantes.

{==OPTION==}
 * {==El examen del panel administrativo indicó que no existe funcionalidad de registro y monitoreo, en particular respecto a los eventos de inicio de sesión.==}
 * {==Las conversaciones con el personal de TI relevante indicaron que no se recibieron alertas durante el envío de numerosos intentos fallidos de inicio de sesión y escaneos de vulnerabilidades.==}
 * {==Durante el período de pruebas, Dionach no fue contactado para confirmar si las posibles alertas o registros generados en los sistemas de {==CLIENTNAME==} fueron activados por las herramientas y metodologías de Dionach.==}
 * {==...==}
#### Impacto: Medio
La falta de registro y monitoreo priva a las organizaciones de la supervisión necesaria para identificar y gestionar posibles ataques. Adicionalmente, es posible que los registros que podrían utilizarse en investigaciones forenses o planes de respuesta a incidentes no estén disponibles.
#### Probabilidad: Bajo
Los atacantes suelen aprovechar la falta de registro y monitoreo suficiente al atacar organizaciones. Los registros de seguridad pueden encontrarse frecuentemente en la infraestructura, como en bases de datos, firewalls o copias de seguridad del sistema.{==OPTION: Remove if strong evidence==} Dado que los puntos anteriores podrían ser falsos positivos, este problema se incluye por exhaustividad para alinearse con los requisitos del OWASP Top 10.
#### Recomendación
Se recomienda coordinar con el personal de TI relevante e investigar los registros de la aplicación y del servidor generados tras esta evaluación de seguridad, para garantizar que el registro y monitoreo sean suficientes. Asimismo, se deben revisar los procedimientos actuales de registro y monitoreo, y si es necesario, actualizarlos para cubrir todas las necesidades de seguridad en esta área. Se debe realizar una evaluación de riesgos para determinar si es necesario implementar un registro y monitoreo adicional dentro de la aplicación.

{==OPTION: WordPress==}Para WordPress existen varios plugins que pueden facilitar el registro y monitoreo, como "WP Security Audit Log".

Para mayor información, véase el siguiente artículo:

[https://owasp.org/Top10/A09_2021-Security_Logging_and_Monitoring_Failures/]()
