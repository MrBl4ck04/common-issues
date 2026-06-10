---
category: "CRY"
cvss: "4.6"
---
### Redes Inalámbricas con Cifrado WEP
Las redes inalámbricas con los SSIDs listados a continuación están protegidas por el protocolo de seguridad Wired Equivalent Privacy (WEP).

{==SSID_LIST==}

Aunque WEP es mejor que una red sin cifrado, presenta una serie de debilidades conocidas y, interceptando una cantidad suficientemente grande de datos de la red inalámbrica, aproximadamente cincuenta mil paquetes, un atacante puede identificar fácilmente la clave WEP en uso. Esta clave puede ser utilizada posteriormente por el atacante para conectarse a la red inalámbrica.

{==OPTION==} Nota: debido al bajo uso de las redes inalámbricas, Dionach no intentó descifrar las claves inalámbricas dado el tiempo que habría requerido y porque el personal de TI determinó que no era necesaria una prueba de concepto.
#### Impacto: Alto
El cifrado WEP presenta una serie de fallas técnicas conocidas que podrían permitir a un atacante con un volumen suficiente de tráfico cifrado interceptado identificar la clave para realizar una conexión autenticada a la red inalámbrica.
#### Probabilidad: Medio
Romper el cifrado WEP es relativamente sencillo y existen numerosos tutoriales disponibles en línea. Además, la naturaleza de las comunicaciones en redes inalámbricas significa que muchos de los ataques contra la red pueden realizarse sin ser detectados y, en algunos casos, sin necesidad de estar físicamente en el sitio durante más de unos pocos minutos a la vez. {==OPTION==} Como la red "{==SSID==}" no estaba siendo utilizada por dispositivos cliente durante el período de prueba, podría llevar un tiempo considerable que un atacante obtuviera una cantidad suficiente de datos cifrados para obtener la clave.
#### Recomendación
Se recomienda reemplazar la red basada en WEP por una red basada en WPA2 con carácter urgente.
