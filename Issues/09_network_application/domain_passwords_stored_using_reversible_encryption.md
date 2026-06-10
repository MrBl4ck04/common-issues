---
category: "ATH"
cvss: "2.3"
---
### Contraseñas de Dominio Almacenadas con Cifrado Reversible
Se encontró que un pequeño número de usuarios en el dominio de Active Directory {==DOMAIN==} tienen contraseñas almacenadas mediante cifrado reversible. Esto significa que las contraseñas en texto claro de estas cuentas pueden ser descifradas por un atacante con derechos de Administrador de Dominio, o con acceso a una copia de seguridad de un controlador de dominio. Las cuentas se listan a continuación:

{==LIST==}

Esta función se utiliza típicamente cuando los servicios emplean protocolos de autenticación como HTTP Digest Authentication y CHAP, que requieren las contraseñas en texto claro para funcionar correctamente.
#### Impacto: Medio
Un atacante podría obtener contraseñas en texto claro de todos los usuarios del dominio. Esto podría resultar en que dichas contraseñas sean reutilizadas para autenticarse en otros sistemas (véase la sección {==XREFPasswordReuse==}), o como parte de ataques adicionales.
#### Probabilidad: Bajo
Un atacante primero necesitaría haber obtenido acceso administrativo a un Controlador de Dominio para obtener estos hashes, o haberlos recuperado de una copia de seguridad robada o mediante acceso físico al sistema.
#### Recomendación
{==OPTION==} El almacenamiento de contraseñas mediante cifrado reversible se encontró deshabilitado en el dominio, y el reducido número de cuentas sugiere que son cuentas heredadas que no han sido utilizadas durante un tiempo. Si las cuentas ya no son necesarias, se recomienda deshabilitarlas; también se deben cambiar las contraseñas de estas cuentas para que la nueva contraseña quede almacenada como un hash NTLM.
{==OPTION==} A menos que sea estrictamente necesario, deshabilite el almacenamiento de contraseñas con cifrado reversible configurando la siguiente directiva de grupo en "Deshabilitado":

```
Computer Configuration\Policies\Windows Settings\Security Settings\Account Policies\Password Policy\Store password using reversible encryption
```

Tenga en cuenta que, una vez configurada esta directiva, las contraseñas cifradas de forma reversible permanecerán almacenadas hasta que los usuarios las cambien. Por lo tanto, se deben establecer procesos para expirar y cambiar todas las contraseñas actuales.

El siguiente artículo de Microsoft contiene más detalles:

[https://docs.microsoft.com/en-gb/windows/device-security/security-policy-settings/store-passwords-using-reversible-encryption]()
