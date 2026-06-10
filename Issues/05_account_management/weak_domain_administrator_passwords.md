---
category: "PWD"
cvss: "9.6"
---
### Contraseñas Débiles de Administradores de Dominio
Se observó que la{s||} siguiente{s||} cuenta{s||}, que {era||eran} miembro{s||} de {==los==} grupos de seguridad de dominio privilegiados ({==Administrators, Domain Admins y Enterprise Admins==}), {tenía||tenían} contraseña{s||} débiles:

{==|User|Masked Passwords|==}
{==|----|----|==}
{==|Test|Pa******d!|==}

{==OPTION==} Aunque {estas||esta} cuenta{s||} privilegiada{s||} de dominio {tienen||tiene} contraseña{s||} que cumplen{e||} con la política de contraseñas del dominio, se consideran débiles ya que están basadas en {==DESCRIPTION OF PATTERNS==}.
#### Impacto: Alto
Comprometer {cualquiera de estas cuentas||esta cuenta} le otorgaría a un atacante el control total sobre todo el dominio de Active Directory {==DOMAINNAME==}. Esto podría resultar en el compromiso completo del entorno organizacional.
#### Probabilidad: Alto
En algunos casos, {estas||esta} contraseña{s||} serían adivinadas rápidamente. Existen múltiples ataques en un entorno de Active Directory (por ejemplo, kerberoasting, protocolos de difusión, conexiones SMB forzadas, etc.) que permiten a los atacantes recuperar los hashes de contraseñas de usuarios de dominio. Luego se pueden utilizar técnicas de descifrado offline para revelar las contraseñas en texto claro.
#### Recomendación
Se recomienda asegurarse de que todas las cuentas, especialmente aquellas con altos privilegios, estén protegidas con una frase de contraseña robusta o una contraseña única generada aleatoriamente que también cumpla con la política de contraseñas vigente. Una frase de contraseña robusta típicamente consiste en una cadena única generada aleatoriamente que no contenga el nombre de usuario de la cuenta, frases comunes, detalles de la organización, ni secuencias alfanuméricas conocidas. Para ayudar a los usuarios a crear frases de contraseña memorables, considere combinar tres o más palabras aleatorias del diccionario y luego aplicar modificadores para cumplir con los requisitos de complejidad.

Adicionalmente, considere implementar una política de contraseñas detallada para las cuentas privilegiadas. Consulte el siguiente artículo de Microsoft:

[https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/get-started/adac/introduction-to-active-directory-administrative-center-enhancements--level-100-#fine_grained_pswd_policy_mgmt]()

Finalmente, considere realizar auditorías periódicas de contraseñas. Los siguientes enlaces muestran cómo auditar contraseñas de Active Directory:

[https://www.dionach.com/active-directory-password-auditing-part-1-dumping-the-hashes]()
[https://www.dionach.com/active-directory-password-auditing-part-2-cracking-the-hashes]()
[https://www.dionach.com/active-directory-password-auditing-part-3-analysing-the-hashes]()
