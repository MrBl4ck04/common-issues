---
category: "PWD"
cvss: "8.8"
---
### Contraseñas Débiles de Usuarios de Dominio
Se observó que las cuentas de usuario de dominio utilizaban contraseñas débiles ({==X==} de {==X==} cuentas de usuario activas), incluyendo varias cuentas administrativas (véase la sección {==XREF==}). Si bien estas contraseñas pueden cumplir con la política de contraseñas vigente, se consideran débiles ya que están basadas en los siguientes patrones fácilmente adivinables:

 * {==Variaciones del nombre de usuario;==}
 * {==Variaciones de datos organizacionales (como la dirección y el nombre de la organización);==}
 * {==Variaciones de contraseñas comunes (como Password y 123456);==}
 * {==Variaciones de la fecha del último cambio de contraseña;==}
 * {==Conocimiento de procedimientos internos;==}
#### Impacto: Medio
Cualquier persona que adivine estas contraseñas u las obtenga por otros medios podría obtener acceso a sistemas o datos sensibles o inapropiados. Las acciones realizadas por una cuenta comprometida podrían ser atribuidas incorrectamente al titular de la cuenta. Esto podría resultar en violaciones de confidencialidad y daño reputacional para la organización.
#### Probabilidad: Alto
Algunas de las contraseñas débiles identificadas resultaron ser triviales y fácilmente adivinables. Además, muchas de estas contraseñas podrían obtenerse mediante el descifrado offline de hashes de contraseñas.
#### Recomendación
Se recomienda asegurarse de que todas las cuentas estén protegidas con una frase de contraseña que sea aplicada técnicamente mediante una política de contraseñas. Una frase de contraseña robusta generalmente está compuesta por al menos tres palabras aleatorias que no estén basadas en el nombre de usuario, frases comunes, detalles de la organización, ni secuencias alfanuméricas conocidas.

Considere realizar auditorías periódicas de contraseñas. Los siguientes enlaces muestran cómo auditar contraseñas de Active Directory:

[https://www.dionach.com/active-directory-password-auditing-part-1-dumping-the-hashes]()
[https://www.dionach.com/active-directory-password-auditing-part-2-cracking-the-hashes]()
[https://www.dionach.com/active-directory-password-auditing-part-3-analysing-the-hashes]()
