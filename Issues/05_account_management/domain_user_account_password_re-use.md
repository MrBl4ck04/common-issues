---
category: "PWD"
cvss: "8.7"
---
### Reutilización de Contraseñas de Cuentas de Usuario de Dominio
La auditoría de las cuentas de usuario activas en el dominio de Active Directory {==DOMAIN==} identificó que {==NUM==} usuarios ({==PERCENT==}%) tenían contraseñas no únicas. Las {==20==} contraseñas más comunes en uso se muestran a continuación. Tenga en cuenta que, debido a la forma en que Windows almacena las contraseñas, incluso si el hash de la contraseña no puede ser descifrado para obtener el texto claro, es posible determinar que dos contraseñas son idénticas.

{==TABLE==}

Se encontró que los siguientes usuarios tenían contraseñas coincidentes. Las cuentas con privilegios se resaltan en negrita.

{==LIST OF USERS, create an Appendix if too many==}

{==OPTION==} Compartir contraseñas entre cuentas estándar y privilegiadas de dominio aumenta considerablemente el riesgo de compromiso del dominio. Si un atacante descubre la contraseña de alguna de las cuentas con bajos privilegios listadas anteriormente, puede tomar el control de las cuentas privilegiadas que comparten la misma contraseña, mediante ataques como el password spraying.
#### Impacto: Alto
Un atacante que adivine u obtenga la contraseña de cualquiera de estos usuarios podría potencialmente comprometer otras cuentas de usuario. {==OPTION==} En algunos casos se observó que las cuentas regulares y las cuentas administrativas utilizaban la misma contraseña, lo que permitiría a un atacante escalar rápidamente sus privilegios dentro del dominio. Esto podría resultar en el compromiso total del entorno de Active Directory.
#### Probabilidad: Medio
Probar una contraseña obtenida en múltiples sistemas o cuentas de usuario es una estrategia de ataque habitual, especialmente cuando se sabe que varias cuentas pertenecen al mismo usuario. Sin embargo, un atacante necesitaría obtener los hashes de contraseñas o la contraseña en texto claro para explotar este problema.
#### Recomendación
Se recomienda impartir capacitación de concientización para disuadir a los usuarios y al personal de TI de elegir contraseñas comunes o compartir su contraseña entre varias cuentas. Evite usar la misma contraseña para múltiples cuentas de usuario y sistemas, especialmente si alguna de estas cuentas tiene acceso privilegiado. Considere realizar auditorías periódicas de contraseñas para identificar contraseñas débiles o no únicas, incluyendo la revisión de los procesos de creación de contraseñas para garantizar que las cuentas de dominio estén configuradas con contraseñas únicas.

Adicionalmente, asegúrese de que las cuentas de dominio estén configuradas con una frase de contraseña única como parte de los procesos o procedimientos internos.

{==OPTION IF AZURE==} Considere habilitar la Protección de Contraseñas de Microsoft Entra para prevenir el uso de contraseñas comunes. Consulte la siguiente URL para más información:

https://learn.microsoft.com/en-us/entra/identity/authentication/concept-password-ban-bad

https://learn.microsoft.com/en-us/entra/identity/authentication/concept-password-ban-bad-on-premises
