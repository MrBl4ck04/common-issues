---
category: "CRY"
cvss: "3.7"
---
### Redes Inalámbricas con Cifrado Débil
Las redes inalámbricas con SSIDs {==SSID==} y {==SSID==} permiten que los clientes se conecten utilizando cifrado {==OPTION_WEP_OR_WPA-TKIP==}.

{==OPTION==} Aunque WPA-TKIP es considerablemente más robusto que WEP, aún presenta algunas vulnerabilidades en la forma en que se generan las claves de cifrado, lo que podría aumentar la velocidad con la que un atacante intentaría romper la clave precompartida (PSK). Además, las debilidades en la generación de claves de sesión TKIP podrían permitir que alguien con conocimiento previo de la clave precompartida atacara a los usuarios de la red inalámbrica para interceptar sus comunicaciones.

{==OPTION==} Aunque WEP es mejor que una red sin cifrado, presenta vulnerabilidades conocidas en la forma en que se generan las claves de cifrado, lo que permite que un atacante pueda romper la clave precompartida.
#### Impacto: Medio
Las comunicaciones cifradas de las redes inalámbricas podrían ser descifradas por un atacante suficientemente determinado, o por alguien con conocimiento previo de la clave precompartida.
#### Probabilidad: Medio
Los ataques contra redes inalámbricas están bien documentados y existen numerosos tutoriales disponibles libremente en Internet. Además, la naturaleza de las comunicaciones en redes inalámbricas significa que muchos de los ataques contra la red pueden realizarse sin ser detectados y, en algunos casos, sin necesidad de estar físicamente en el sitio durante más de unos pocos minutos a la vez.
#### Recomendación
{==OPTION==} Dado que ningún cliente conectado durante el período de prueba utilizaba WPA-TKIP, se recomienda eliminar el soporte para esta opción y forzar el uso de WPA2-AES, que no es tan vulnerable a los ataques descritos anteriormente.
