---
category: "UPD"
cvss: "7.5"
---
### Fuga de Información Remota por Manejo de Paquetes IKEv1 en Cisco
El servicio IKE que se ejecuta en el dispositivo{s||} Cisco IOS remoto listado{s||} anteriormente {son||es} vulnerable a una vulnerabilidad de divulgación de información, conocida como BENIGNCERTAIN, en el subsistema Internet Key Exchange versión 1 (IKEv1), debido al manejo incorrecto de solicitudes de negociación de seguridad IKEv1.

Es posible enviar paquetes UDP especialmente diseñados al puerto 500, a los que el dispositivo VPN responderá con contenidos parciales de memoria, resultando en la divulgación de información confidencial como credenciales de conexión VPN. A continuación se muestra un ejemplo del contenido parcial de memoria recuperado:

{==HOST==}
```
{==HEXDUMP==}
```

{==OPTION==} Se indica que durante la prueba no se observó información sensible como la clave precompartida de la VPN ni ningún ajuste de configuración en el contenido de memoria devuelto; sin embargo, un atacante con más tiempo podría obtener dicha información.
#### Impacto: Alto
Un atacante no autenticado podría intentar recuperar información sensible del dispositivo de red, incluyendo credenciales o ajustes de configuración, lo que podría comprometer los detalles de la conexión VPN o el propio dispositivo. Esto podría otorgar a un atacante anónimo un punto de acceso en la red interna de {==CLIENTNAME==}, permitiéndole lanzar ataques adicionales contra sistemas internos sensibles.
#### Probabilidad: Alto
Esta es una vulnerabilidad ampliamente divulgada, que está siendo explotada activamente y para la cual se han publicado herramientas de explotación automatizadas.
#### Recomendación
Se recomienda actualizar el firmware de los dispositivos Cisco a la última versión. Puede encontrarse más información en las siguientes URLs:

[https://tools.cisco.com/security/center/content/CiscoSecurityAdvisory/cisco-sa-20160916-ikev1]()
[https://blogs.cisco.com/security/shadow-brokers]()

Además, se recomienda revisar las políticas y procedimientos actuales relacionados con la actualización y aplicación de parches en dispositivos y servicios de red, para garantizar que los sistemas sean parcheados oportunamente y así defenderse contra amenazas emergentes.
