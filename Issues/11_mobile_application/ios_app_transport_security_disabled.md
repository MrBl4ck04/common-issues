---
category: "MOB-COM"
cvss: "2.9"
---
### App Transport Security de iOS Deshabilitado
Se observó que App Transport Security (ATS) estaba deshabilitado en la aplicación iOS. La política "NSAllowsArbitraryLoads" está configurada en "true" en el archivo Info.plist de la aplicación, lo que significa que ATS está deshabilitado, como se muestra a continuación.

/private/var/containers/Bundle/Application/{==UUID==}/{==APPNAME==}/Info.plist
```
<dict>
  <key>
  NSAllowsArbitraryLoads
  </key>
  <true/>
<dict>
```

ATS fue introducido en iOS versión 9.0 y permite a los desarrolladores de aplicaciones móviles implementar una política de seguridad de red para sus aplicaciones en el lado del cliente, evitando el uso de protocolos en texto claro, certificados autofirmados inválidos para conexiones TLS y suites de cifrado débiles.

Puede encontrarse más información sobre ATS en las siguientes URLs:

[https://developer.apple.com/library/archive/documentation/General/Reference/InfoPlistKeyReference/Articles/CocoaKeys.html#//apple_ref/doc/uid/TP40009251-SW35]()
[https://books.nowsecure.com/secure-mobile-development/en/ios/implement-app-transport-security.html]()
#### Impacto: Medio
Un atacante podría interceptar información sensible y utilizarla para realizar ataques adicionales, como el secuestro de sesiones de usuarios. Esto afectaría la reputación de {==CLIENTNAME==} si los atacantes pudieran explotar este problema.
#### Probabilidad: Bajo
Esta configuración sería muy difícil de explotar. Un atacante debe estar en la misma red que la víctima y realizar un ataque de man-in-the-middle.
#### Recomendación
Se recomienda forzar ATS configurando la clave "NSAllowsArbitraryLoads" en NO. Para iOS 9.0, las claves "NSExceptionAllowsInsecureHTTPLoads" o "NSThirdPartyExceptionAllowsInsecureHTTPLoads" pueden utilizarse para establecer excepciones para cualquier dominio donde TLS no pueda forzarse. Apple originalmente planeó requerir que todas las aplicaciones enviadas a la App Store admitieran ATS en enero de 2017; sin embargo, extendió el plazo sin anunciar una fecha definitiva.

Para obtener más información sobre cómo configurar ATS, consulte los enlaces listados anteriormente.
