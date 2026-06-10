---
category: "{==APP-CNF/CNF==}"
cvss: "5.3"
---
### Dispositivos VPN Cisco con Soporte de Modo Agresivo
El endpoint{s||} VPN de Cisco afectado{s||} soporta{n||} el modo agresivo IKE (Internet Key Exchange) sobre el puerto UDP 500. El modo agresivo devuelve el hash de la clave precompartida (PSK) al cliente como parte del proceso de handshake, lo que puede permitir a un atacante realizar un ataque de brute force offline contra el hash para descubrir la contraseña.

[https://www.securityfocus.com/bid/7423]()
#### Impacto: Medio
Un atacante que obtenga una PSK válida podría realizar un ataque de brute force o de diccionario contra el hash para intentar descubrir la contraseña. Si se encuentra la contraseña, esto podría combinarse con un nombre de grupo VPN válido para obtener acceso a la red interna.
#### Probabilidad: Bajo
Un atacante necesitaría conocer un nombre de grupo VPN válido, y se requeriría una PSK relativamente débil para explotar este problema con éxito.
#### Recomendación
Se recomienda deshabilitar el soporte del modo agresivo con el siguiente comando. Tenga en cuenta que esto dejará la VPN inaccesible para cualquier cliente que requiera el modo agresivo.

```
crypto isakmp aggressive-mode disable
```

Puede encontrarse más información en el siguiente enlace:

[https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/security/a1/sec-a1-cr-book/sec-cr-c4.html]()
