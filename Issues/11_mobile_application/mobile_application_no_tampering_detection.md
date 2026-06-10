---
category: "MOB-TAM"
cvss: "2"
---
### Aplicación Móvil Sin Detección de Manipulación
{==NOTE for iOS this is way more difficult, so likelihood could be lower==}
La aplicación móvil{s do|| does} no verifica si {their||its} código de aplicación ha sido modificado. Esto significa que un atacante puede alterar el comportamiento de la aplicación en tiempo de ejecución, {==OPTION Android==} o modificar su código fuente y recompilarlo, firmándolo con un certificado personalizado.

{==XREF POC if something meaningful can be done, for example, are you able to patch the APK to bypass login pages.==}
#### Impacto: Medio
Un atacante que manipule la aplicación podría eludir las protecciones de seguridad implementadas. {==OPTION Android==}Adicionalmente, un atacante podría inyectar código malicioso en la aplicación{s||} afectando a usuarios legítimos.
#### Probabilidad: Bajo
Modificar el código de una aplicación requiere un nivel significativo de habilidad y conocimiento. {==OPTION==} Además, la aplicación{s do|| does} no parece depender de código del lado del cliente para gestionar información sensible ni proporcionar funcionalidades críticas.
#### Recomendación
Se recomienda modificar la aplicación{s||} para incluir verificaciones que comparen {their||its} firma con la firma del desarrollador de {==CLIENTNAME's==}. Asimismo, considere modificar la aplicación para enviar una notificación a los servidores de {== CLIENTNAME's==} con la firma incorrecta para su análisis. Estas verificaciones deben realizarse periódicamente en tiempo de ejecución para detectar modificaciones del código fuente en tiempo real. Consulte la siguiente página de OWASP para más información:

[https://owasp.org/www-project-mobile-top-10/2016-risks/m8-code-tampering]()

{==OPTION Android==}El siguiente artículo describe varios mecanismos de protección que pueden implementarse en una aplicación Android para disuadir a los atacantes de manipularla:

[https://www.dionach.com/blog/android-binary-protection-methods]()

Tenga en cuenta que, aunque las medidas de verificación anti-manipulación aumentarán la dificultad para modificar la aplicación, no pueden impedir a un atacante determinado y hábil.
