---
category: "PRV"
cvss: "N/A"
---
### Separación Insuficiente de Cuentas por Privilegio
Se observó que el miembro{s del personal listados a continuación||} del personal {tenía||tenían} derechos de administrador de dominio en su{s||} cuenta{s||} de usuario principal{es||}, que {utilizan||utiliza} para todas las actividades diarias, incluyendo la recepción de correos electrónicos y la navegación por Internet.

{==ACCOUNT_LIST==}
#### Impacto: Alto
Si {estas||esta} cuenta{s son||es} comprometida{s||}, esto llevaría inmediatamente al compromiso total de la red. Adicionalmente, si el usuario{s se infecta||} con malware, en particular ransomware, este se ejecutará con plenos privilegios administrativos sobre el dominio y podría afectar potencialmente a un gran número de sistemas. Asimismo, si un equipo queda desatendido con {estas||esta} cuenta{s||} con sesión iniciada, esto resultaría en el compromiso total de la red. Esto podría resultar en consecuencias catastróficas para la organización.
#### Probabilidad: Medio
{Estos||Este} usuario{s||} podrían ser comprometidos como parte de un ataque dirigido, como un correo electrónico de spear phishing, o en una campaña de malware no dirigida, o un atacante tendría que obtener acceso sin supervisión al sistema del usuario con una sesión iniciada.
#### Recomendación
Se recomienda asegurarse de que los usuarios, incluido el personal de TI, no tengan derechos administrativos en sus cuentas principales. En cambio, se les debe exigir que utilicen "runas" o inicien sesión con una cuenta secundaria cuando se requieran derechos administrativos. Consulte las siguientes pautas de Microsoft para la implementación de hosts administrativos seguros:

[https://docs.microsoft.com/en-us/windows-server/identity/ad-ds/plan/security-best-practices/implementing-secure-administrative-hosts]()
