---
category: "ATH"
cvss: "2.3"
---
### Windows Almacena Contraseñas en Caché
El sistema{s||} afectado {were||is} observado almacenando en caché las credenciales de inicio de sesión de los usuarios en la base de datos del administrador de cuentas de seguridad local (SAM).
#### Impacto: Medio
Un atacante con acceso a los hashes de contraseñas almacenados en caché podría llevar a cabo ataques de descifrado de contraseñas sin conexión para obtener credenciales de inicio de sesión válidas. Estas credenciales podrían utilizarse para lanzar ataques adicionales en la red interna.
#### Probabilidad: Bajo
Un atacante necesitaría tener acceso a nivel de administrador o SYSTEM en los hosts listados anteriormente para obtener los hashes almacenados en caché. Además, los usuarios necesitarían utilizar contraseñas bastante débiles, como palabras del diccionario o frases comunes, para que las contraseñas puedan ser descifradas.
#### Recomendación
Se recomienda deshabilitar el almacenamiento en caché de las credenciales de inicio de sesión de Windows configurando la siguiente directiva de grupo en 0:

```
Computer Configuration\Windows Settings\Security Settings\Local Policies\Security Options\Interactive logon: Number of previous logons to cache (in case domain controller is not available)
```

Tenga en cuenta que pueden existir problemas de disponibilidad, especialmente en laptops, que podrían impedir que los usuarios inicien sesión correctamente si el almacenamiento en caché no está habilitado. Más información disponible en el siguiente artículo:

[https://learn.microsoft.com/en-gb/previous-versions/windows/it-pro/windows-10/security/threat-protection/security-policy-settings/interactive-logon-number-of-previous-logons-to-cache-in-case-domain-controller-is-not-available]()
