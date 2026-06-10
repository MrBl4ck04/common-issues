---
category: "MOB-CRP"
cvss: "1.6"
---
### Capturas de Pantalla en Caché de iOS Sin Cifrar
{==NOTE: Depending on the nature of the app and info on the screenshots adjust risk levels from informational to medium==}
Para proporcionar las transiciones visuales en su interfaz, iOS captura y almacena instantáneas como imágenes en el sistema de archivos local. Esto ocurre cuando una aplicación se suspende (en lugar de cerrarse), ya sea al presionar el botón de inicio, realizar una llamada telefónica o cuando ocurre otro evento que suspende la aplicación. Estas imágenes frecuentemente contienen datos del usuario y de la aplicación, como se muestra en el siguiente ejemplo, donde un atacante puede obtener acceso a {==sensitive data such as credit cards, passwords, address==}.

{==XREF SCREENSHOT PATH && SCREENSHOT==}
#### Impacto: Alto
Un usuario malicioso que acceda a estas imágenes en caché podría obtener acceso a {==sensitive data such as credit cards, passwords, address==}.
#### Probabilidad: Bajo
Un atacante necesitaría tener acceso root a los archivos locales de un dispositivo robado o perdido para poder explotar esta vulnerabilidad.
#### Recomendación
Se recomienda superponer una imagen, por ejemplo una pantalla difuminada, cuando la aplicación pase al estado de segundo plano. La imagen superpuesta "enmascarará" la pantalla actual, cubriendo así cualquier información sensible que pudiera estar visible. Esto puede lograrse sobreescribiendo el método "applicationDidEnterBackground". Consulte el siguiente artículo para más información:

[https://developer.apple.com/library/archive/qa/qa1838/_index.html]()
