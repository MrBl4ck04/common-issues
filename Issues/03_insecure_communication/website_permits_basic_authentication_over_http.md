---
category: "APP-DAT"
cvss: "6.5"
---
### El Sitio Web Permite Autenticación Básica Sobre HTTP
El sitio web disponible en las URL{s||} listadas anteriormente permite la autenticación básica sobre HTTP en texto claro para las carpetas indicadas a continuación. La autenticación básica utiliza una versión codificada en Base64 de las credenciales ingresadas, en lugar de enviarlas en texto claro; sin embargo, estas pueden ser decodificadas en tiempo real, lo que permite a un atacante obtener las credenciales del tráfico interceptado. Tenga en cuenta que puede haber otras carpetas web que también permitan la autenticación básica sobre HTTP.

{==URL==}
```
{==/folder/==}
```
#### Impacto: Alto
Un atacante en una red local de alguien que accede a estas carpetas puede intentar interceptar la comunicación, decodificar las credenciales y luego iniciar sesión en el sistema como ese usuario. Esta vulnerabilidad también permite obtener credenciales mediante ataques del lado del cliente, como cross-site scripting, sin el conocimiento ni la interacción del usuario.
#### Probabilidad: Bajo
Este problema requeriría que un atacante intercepte el tráfico de un usuario autorizado, o lo manipule para que pase sus credenciales a estos sitios web, sobre una red compartida.
#### Recomendación
Si se requiere autenticación básica, se recomienda asegurarse de que se realice sobre una conexión HTTPS cifrada, asegurada con un certificado digital firmado por una Autoridad Certificadora de confianza. Además, se recomienda revisar la configuración del firewall del servidor web para evitar el acceso a este servicio desde Internet.
