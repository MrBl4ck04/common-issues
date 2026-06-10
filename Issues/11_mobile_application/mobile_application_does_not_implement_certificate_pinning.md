---
category: "MOB-COM"
cvss: "3"
---
### Aplicación Móvil Sin Implementación de Certificate Pinning
{==NOTE: SSL certificate validation is different from certificate pinning, although related. If they do not validate certificates at all and MitM to steal credentials is possible, increase this to medium==}
{==OPTION Pinning Only:==}La aplicación móvil{s do|| does} no implementa certificate pinning para garantizar que la app{s connect|| connects} se conecte al servidor {== API web server==} de soporte con el certificado SSL y la clave pública esperados.

{==OPTION SSL Validation & Pinning:==}La aplicación móvil{s neither validate|| neither validates} no valida certificados SSL ni {implement ||implements} certificate pinning para garantizar que la app{s connect|| connects} se conecte al servidor {== API web server==} de soporte con el certificado SSL y la clave pública esperados.

Como consecuencia, las comunicaciones HTTPS podrían ser interceptadas por un servidor proxy intermedio, o podrían permitir a un atacante realizar un ataque de hombre en el medio{==OPTION Pinning Only:==}, si presenta un certificado de confianza similar.
#### Impacto: Medio
Información potencialmente sensible, {==such as personal details==}, podría ser interceptada mientras transita por la red. Además, un usuario malicioso podría interceptar el tráfico mediante un proxy web para comprender mejor cómo la aplicación interactúa con el servidor API de soporte.
#### Probabilidad: Bajo
El atacante debe controlar un servidor proxy que presente un certificado SSL firmado por una autoridad de certificación de confianza, o para el cual exista una excepción preconfigurada en el dispositivo del usuario.
#### Recomendación
Se recomienda implementar SSL pinning para la aplicación móvil{s||}. La siguiente guía de OWASP proporciona información detallada sobre cómo implementarlo en {==Android AND/OR iOS==}:

[https://owasp.org/www-community/controls/Certificate_and_Public_Key_Pinning]()

{==OPTION Android:==} El siguiente fragmento de código de la documentación oficial de Android, para confiar en autoridades de certificación desconocidas, también puede utilizarse como guía para implementar SSL pinning.

[https://developer.android.com/privacy-and-security/security-ssl#UnknownCa]()

Tenga en cuenta que, aunque el SSL pinning aumenta la dificultad para que un atacante realice los ataques descritos anteriormente, no impedirá completamente que un atacante determinado y hábil lo eluda en un dispositivo {==rooted or jailbroken==} {==IF: (see section XREF-RootJailBreakDetection)==}.
