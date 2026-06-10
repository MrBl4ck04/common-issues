---
category: "NET"
cvss: "5.2"
---
### Redes Inalámbricas Potencialmente No Autorizadas e Inseguras
Se detectó una red inalámbrica que no corresponde a un SSID esperado y que podría estar ubicada en las instalaciones de {==CLIENTNAME==}.

{==OPTION1==} Las redes inalámbricas listadas a continuación fueron detectadas desde el {==EXTERNAL_LOCATION_LIKE_CARPARK==} de {==CLIENTNAME==}, que no está inmediatamente adyacente a otros negocios o propiedades domésticas, lo que podría significar que la señal provenía del edificio {==CLIENTNAME_BULIDING==}. Las redes estaban siendo ofrecidas por un dispositivo cuya dirección MAC sugiere que es un punto de acceso inalámbrico basado en {==VENDORNAME==}:

{==SSIDLIST==}

{==ALTERNATIVETEXT==} La auditoría inalámbrica en el sitio {==LOCATION==} detectó una red inalámbrica llamada "{==SSID==}" que utiliza cifrado {==ENCRYPTIONTYPE==} operando desde un dispositivo con la dirección MAC {==MACADDRESS==}. Cabe señalar que este SSID no estaba dentro del alcance de las pruebas, por lo que no se realizaron pruebas adicionales sobre él.

{==OPTION==} Estas redes no estaban dentro del alcance de las pruebas, por lo que no se intentó un ataque; sin embargo, se observó que utilizaban el método de cifrado WEP obsoleto, que es conocido por ser inseguro (ver sección {==XREF==}).
#### Impacto: Medio
Los puntos de acceso no autorizados podrían permitir accidentalmente que un atacante acceda a sistemas y recursos internos privilegiados.
#### Probabilidad: Bajo
{==OPTION1==} WEP es ampliamente conocido por ser vulnerable y existen muchas herramientas automatizadas que pueden utilizarse contra él para obtener acceso a la red inalámbrica protegida por WEP. Sin embargo, este punto de acceso podría ser independiente de las redes de {==LOCATION==} y podría estar emanando desde una propiedad de terceros.

{==ALTERNATIVETEXT==} Esta señal podría provenir de propiedades cercanas no relacionadas, de un dispositivo personal no conectado al equipo de {==CLIENTNAME==}, o podría estar siendo utilizada en un sistema aislado de {==CLIENTNAME==}. {==OPTION_IF_WEP==} Los ataques contra WEP son bien conocidos y las herramientas automatizadas significan que el nivel de conocimiento o habilidad requerido para un ataque exitoso no es significativo dado suficiente tiempo para la recolección de tráfico cifrado.
#### Recomendación
Se recomienda investigar este SSID para determinar si proviene de las instalaciones de {==CLIENTNAME==}. De ser así, determinar la función de la red y la ubicación del punto de acceso inalámbrico. Si se va a mantener, actualizar el cifrado de WEP a WPA2.
