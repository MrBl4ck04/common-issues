---
category: "TBA"
cvss: "TBA"
---
### Autenticación Multifactor No Utilizada
{==Best practices|NCSC==} recomiendan utilizar un mecanismo de credencial secundario para desbloquear el dispositivo tras el arranque, como Windows Hello for Business. Windows Hello for Business permite al usuario iniciar sesión con un código PIN o datos biométricos vinculados al dispositivo, aplicando así un mecanismo de autenticación multifactor robusto.

Aunque un PIN pueda parecer similar a una contraseña, Windows Hello for Business ofrece las siguientes características:

 * El PIN está vinculado al dispositivo, lo que significa que no puede utilizarse en ningún otro lugar fuera de ese dispositivo específico. Si un PIN es comprometido, no puede ser reutilizado fácilmente por un atacante.
 * El PIN puede estar respaldado por hardware (TPM), que incluye múltiples mecanismos de seguridad física para hacerlo resistente a manipulaciones; el software malicioso no puede interferir con las funciones de seguridad del TPM.
 * El PIN puede ser complejo y estar sujeto al mismo nivel de restricciones y políticas que una contraseña.
#### Impacto: Medio
Un atacante que obtenga acceso a la contraseña de un usuario podría autenticarse como dicho usuario en cualquier máquina conectada a la red. Esto podría resultar en el acceso no autorizado a sistemas y datos sensibles de la organización.
#### Probabilidad: Medio
Un atacante necesitaría disponer de una contraseña válida para aprovechar la ausencia de autenticación multifactor.
#### Recomendación
Se recomienda considerar el uso de autenticación multifactor, como Windows Hello for Business, para los dispositivos de usuario. Se puede encontrar más información sobre Windows Hello for Business en el siguiente artículo de Microsoft:

[https://docs.microsoft.com/en-us/windows/access-protection/hello-for-business/hello-identity-verification]()
