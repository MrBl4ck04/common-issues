---
category: "CRY"
cvss: "3.7"
---
### Redes Inalámbricas con Cifrado WPA
La{||s} red{||es} inalámbrica{||s} listada{||s} a continuación permit{||en} que los clientes se conecten utilizando cifrado Wi-Fi Protected Access (WPA).

{==SSID_LIST==}

Cabe señalar que tanto WPA (usando TKIP) como WPA2 (usando AES) existen, siendo WPA2 actualmente el protocolo inalámbrico más robusto. Han surgido desarrollos recientes que sugieren la existencia de varias vulnerabilidades dentro del protocolo WPA. Aunque en gran medida teóricas, las demostraciones usando configuraciones específicas de WPA han mostrado que puede ser comprometido en un período de tiempo relativamente corto. Estos tipos de exploits no son actualmente ampliamente conocidos ni empleados, pero con el tiempo WPA podría volverse tan fácil de romper como actualmente lo es WEP. El mismo problema no afecta actualmente a WPA2 con AES.
#### Impacto: Medio
Las comunicaciones cifradas de las redes inalámbricas podrían ser descifradas por un atacante suficientemente determinado, o por alguien con conocimiento previo de la clave precompartida.
#### Probabilidad: Medio
Los ataques contra redes inalámbricas están bien documentados y existen numerosos tutoriales disponibles libremente en línea. Además, la naturaleza de las comunicaciones en redes inalámbricas significa que muchos de los ataques contra la red pueden realizarse sin ser detectados y, en algunos casos, sin necesidad de estar físicamente en el sitio durante más de unos pocos minutos a la vez.
#### Recomendación
Se recomienda migrar las redes inalámbricas WPA a servicios basados únicamente en WPA2.
