---
category: "CNF"
cvss: "8.7"
---
### Gestión Insuficiente de Cuentas de Servicio
Se identificó el uso de cuentas de servicio dentro del dominio {==XREF_Domain==}. Estas cuentas son objetivos principales para los atacantes, ya que frecuentemente tienen privilegios más amplios debido a su necesidad de interactuar con múltiples aplicaciones y sistemas en la red. Como tal, un servicio puede estar asociado con un Service Principal Name (SPN) para ser accesible a través de la red. Los SPNs vinculan una instancia de servicio, como la instancia de SQL server "MSSQLSvc", a la cuenta de servicio que ejecuta dicha instancia. Se observó que las siguientes cuentas de servicio están asociadas con un SPN:

| Cuenta de Servicio | SPN Asociado |
| SQLServiceAcc | MSSQLSvc/HOST.domain.internal |
| | |

Una vulnerabilidad en el protocolo de autenticación Kerberos, conocida como "Kerberoasting", permite a un atacante recuperar el hash de contraseña de cualquier cuenta de servicio asociada con SPNs. En esencia, cuando un usuario desea acceder a un servicio, envía una solicitud al controlador de dominio que incluye el SPN del servicio. El controlador de dominio verifica qué cuenta está ejecutando el servicio y devuelve un Ticket Granting Service (TGS) cifrado con el hash NT de dicha cuenta.

Sin embargo, el controlador de dominio no verifica si el usuario que solicita acceso a un servicio específico está autorizado para hacerlo, lo que significa que cualquier usuario del dominio puede solicitar un TGS para cualquier servicio que tenga un SPN válido. Por lo tanto, un usuario del dominio puede obtener arbitrariamente un TGS de Kerberos cifrado con el hash NT de las respectivas cuentas de servicio. Un atacante puede aprovechar esta vulnerabilidad para atacar el TGS de forma offline en un intento de descifrar las contraseñas de las cuentas de servicio. Un ataque de fuerza bruta offline exitoso permitiría a un atacante recuperar la contraseña en texto plano de cualquier cuenta de servicio mapeada con un SPN.

A continuación se muestra un ejemplo de este ataque realizado con el script "GetUserSPNs.py" de Impacket, disponible públicamente {==OPTION la herramienta Rubeus disponible públicamente se muestra a continuación==}:

{==EXAMPLE==}

La realización de descifrado offline contra estos hashes reveló que la cuenta {==de servicio==} del dominio "{==XREF_ACCOUNT==}" utiliza una contraseña débil (véase la sección {==XREF_WEAK_PASSWORDS/ADMIN_WEAK_PASSWORD==}).{==OPTION_ADMIN_ACCOUNT==} Dado que la cuenta {==de servicio==} del dominio "{==XREF_ACCOUNT==}" forma parte del grupo altamente privilegiado "{==XREF_GROUP==}", un atacante que explote este problema tomará el control total del dominio {==XREF_DOMAIN==}.

{==OPTION_NON_SERVICE_ACCOUNT==} Nótese que la cuenta "{==XREF_ACCOUNT==}" también es una cuenta de usuario de dominio estándar {==también es una cuenta de administrador de dominio==}. Utilizar una cuenta de usuario de dominio estándar {==administrador de dominio==} como cuenta de servicio puede introducir varias vulnerabilidades dentro de un entorno de Active Directory, como se demostró anteriormente con el ataque de Kerberoasting. Además, la naturaleza y sensibilidad de una cuenta de servicio requieren configuraciones específicas y controles estrictos, los cuales no son compatibles con las actividades {==administrativas==} cotidianas de un usuario de dominio estándar {==administrador de dominio==}.

Para más información sobre los SPNs y el funcionamiento del ataque "Kerberoasting", consultar las siguientes URLs:

[https://learn.microsoft.com/en-us/windows/win32/ad/service-principal-names]()
[https://blog.xpnsec.com/kerberos-attacks-part-1]()
#### Impacto: Medio
{==OPTION IF vulnerable account with high priv like DA and weak PWD, impact High==} Un atacante que explote este problema obtendría acceso rápidamente a cuentas con altos privilegios, lo que llevaría al compromiso total del dominio {==XREF_DOMAIN==}.
{==OPTION IF vulnerable account with high priv like DA and NO weak PWD, impact High==} Un atacante que explote este problema obtendría rápidamente acceso a los hashes de contraseñas de cuentas con altos privilegios. Aunque estas cuentas no se observaron usando contraseñas débiles, un atacante podría ser capaz de descifrar los hashes con más tiempo y recursos, lo que podría llevar al compromiso total del dominio {==XREF_DOMAIN==}.
{==OPTION IF vulnerable account(s) with no priv like DA and weak pwd, impact Medium==} Un atacante que explote este problema podría comprometer rápidamente cuentas {==de servicio==} del dominio. Las cuentas {==de servicio==} del dominio comprometidas podrían utilizarse para acceder a recursos o sistemas adicionales, o para intentar ataques de escalada de privilegios dentro del dominio {==XREF_DOMAIN==}.
{==OPTION IF vulnerable account(s) with no priv like DA and NO weak pwd, impact Medium==} Un atacante que explote este problema obtendría rápidamente acceso a los hashes de contraseñas de cuentas {==de servicio==} del dominio. Aunque estas cuentas no se observaron usando contraseñas débiles, un atacante podría ser capaz de descifrar los hashes con más tiempo y recursos, lo que luego podría ser utilizado para escalar privilegios dentro del dominio {==XREF_DOMAIN==}.
#### Probabilidad: Alto
{==OPTION IF weak password, likelihood High==} Existen numerosas herramientas públicas disponibles para explotar este problema. Cualquier usuario de dominio con bajos privilegios podría recuperar los hashes de contraseñas de las cuentas de dominio asociadas con un SPN. Además, se observó que un gran número de cuentas tienen contraseñas débiles {==(véase la sección XREF_WEAK_DOMAIN_USER_PASSWORDS)==}
{==OPTION IF not weak password, likelihood Medium==} Existen numerosas herramientas públicas disponibles para explotar este problema. Cualquier usuario de dominio con bajos privilegios podría recuperar los hashes de contraseñas de las cuentas de dominio asociadas con un SPN. Sin embargo, las cuentas {==de servicio==} del dominio mencionadas anteriormente necesitarían tener contraseñas débiles, lo cual no se observó que fuera el caso.
#### Recomendación
{==OPTION IF SPNs set up for domain user==} Asegurarse de que los SPNs no estén configurados para cuentas de usuario de dominio arbitrarias{==OPTION IF SPNs set up for domain admin==}, especialmente aquellas con privilegios de administrador de dominio.

Se recomienda garantizar que las cuentas de servicio, en particular aquellas con un SPN, estén configuradas de acuerdo con el principio de mínimo privilegio y con frases de contraseña únicas y robustas generadas automáticamente. {==OPTION Las cuentas de servicio no deben requerir privilegios de administrador de dominio.==} Nótese que Microsoft ofrece la posibilidad de gestionar cuentas de servicio mediante Managed Service Account (MSA), lo que garantizará que estas cuentas de servicio utilicen contraseñas complejas y cambiadas periódicamente. Más información puede encontrarse en los siguientes artículos:

[https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/group-managed-service-accounts/group-managed-service-accounts/group-managed-service-accounts-overview]()
[https://techcommunity.microsoft.com/t5/ask-the-directory-services-team/managed-service-accounts-understanding-implementing-best/ba-p/397009]()

Además, asegurarse de que el inicio de sesión interactivo no esté permitido para las cuentas de servicio. Esto puede configurarse a través de Directiva de Grupo con la configuración "Iniciar sesión como servicio", que otorga a las cuentas de servicio acceso limitado a hosts específicos. Más detalles se encuentran a continuación:

[https://learn.microsoft.com/en-us/system-center/scsm/enable-service-log-on-sm?view=sc-sm-2022]()

Por último, realizar revisiones periódicas de todas las cuentas de servicio para asegurarse de que aún son necesarias, no tienen permisos excesivos y utilizan una contraseña robusta.
