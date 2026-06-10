---
category: "MAL"
cvss: "N/A"
---
### Filtrado de Internet Insuficiente
El acceso a Internet no parecía estar filtrado en ninguna de las redes inalámbricas. Como resultado, un atacante puede acceder a sitios web inapropiados y descargar contenido malicioso desde Internet. Por ejemplo:

 * {==OPTION==} Fue posible navegar al sitio web "Exploit-DB", que es un repositorio conocido de exploits públicos en [https://www.exploit-db.com]()
 * {==OPTION==} Fue posible descargar un virus de prueba ficticio "EICAR" desde [https://www.eicar.org/download-anti-malware-testfile/]()
 * {==OPTION==} Fue posible descargar el conocido programa de explotación "Cain and Abel" desde [http://www.oxid.it/cain.html]()
#### Impacto: Medio
Un atacante puede acceder a contenido arbitrario en Internet y descargar software malicioso para comprometer los sistemas afectados o atacar sistemas conectados en la red. Además, el personal podría infectarse con malware o troyanos al navegar por Internet usando las redes inalámbricas. También podría existir una responsabilidad potencial si un atacante hace un uso indebido de la conexión, por ejemplo, para descargar material pirata.
#### Probabilidad: Medio
Un atacante primero necesitaría comprometer un sistema conectado a la red inalámbrica, o el personal necesitaría visitar un sitio web malicioso.
#### Recomendación
Se recomienda garantizar que las solicitudes web sean filtradas a través de un proxy web que bloquee adecuadamente los sitios web no autorizados y maliciosos. {==OPTION==} Se recomienda realizar una evaluación de riesgos para evaluar el riesgo de que el personal de {==CLIENTNAME==} navegue por sitios web potencialmente maliciosos.
