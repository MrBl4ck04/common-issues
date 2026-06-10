---
category: "APP-CNF"
cvss: "6.1"
report_on_external_network_test: true
---
### Redirección de URL Abierta
{El sitio web afectado{s||} {are||is} es vulnerable a la redirección de URL abierta. Un atacante puede redirigir a un usuario a un sitio web de su elección enviando una URL con un {=="parámetro redirect" modificado en la página de inicio de sesión==}, como en la siguiente URL:

{==PoC URL==}

Cuando un usuario {==hace clic en / inicia sesión en==} la URL anterior, será redirigido al sitio web del atacante. Un atacante puede enmascarar esta URL con una ubicación diferente al texto mostrado, como se muestra a continuación:

{==Masked URL==}
#### Impacto: Medio
Un atacante podría utilizar esta vulnerabilidad para agregar legitimidad a páginas de inicio de sesión falsas alojadas en su servidor. Adicionalmente, un atacante podría aprovechar la confianza de los usuarios en el dominio del sitio web{s'||'s} para lanzar ataques de descarga automática (drive-by download) contra sus usuarios.
#### Probabilidad: Medio
Esta es una vulnerabilidad bien conocida; sin embargo, un atacante necesitaría estar suficientemente motivado para atacar a los usuarios del sitio web{s'||'s} de esta manera, y se requiere un elemento de ingeniería social.
#### Recomendación
Se recomienda utilizar validaciones del lado del servidor para restringir las redirecciones a URLs autorizadas. Consulte el siguiente artículo de OWASP para más información:

[https://cheatsheetseries.owasp.org/cheatsheets/Unvalidated_Redirects_and_Forwards_Cheat_Sheet.html]()

Tenga en cuenta que es posible omitir el protocolo de las URLs para indicar que se debe utilizar el protocolo actual, como se muestra en la siguiente URL. Por lo tanto, agregar el nombre del protocolo a una lista de denegación no es suficiente para prevenir este problema.

```
//example.org
```
