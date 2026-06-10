---
category: "PRC"
cvss: "8"
---
### Personal Vulnerable a la Recolección de Credenciales
Se creó un sitio web falso, que se muestra a continuación, con el fin de manipular al personal de {==CLIENTNAME==} para que divulgara sus credenciales a través de un formulario de inicio de sesión especialmente diseñado. El personal de {==CLIENTNAME==} fue manipulado para visitar este sitio web mediante una campaña de correos de spear-phishing dirigidos. Los objetivos fueron identificados como potencialmente vulnerables al haber hecho clic en enlaces ocultos dentro de los correos de phishing iniciales (ver sección {==XREFStaffVulnerableToPhishing==}).

{==LOGIN PAGE SCREENSHOT==}

A continuación se muestra un ejemplo del correo de spear-phishing utilizado:

{==PHISHING EMAIL==}

De las {==NUMBER==} personas identificadas como potencialmente vulnerables, {==NUMBER==} ({==PERCENT==}%) respondieron al correo de spear-phishing, con {==NUMBER==} visitas identificadas. Esto sugiere que algunas personas intentaron acceder al sitio web en múltiples ocasiones. {==NUMBER==} ({==PERCENT==}% de los visitantes ({==PERCENT==}% de los objetivos iniciales) enviaron credenciales al sitio web, {==OPTION ==}aunque {==NUMBER==} de estas fueron identificadas como inválidas. {==OPTION ==}Un desglose completo de las credenciales obtenidas se muestra en el Apéndice {==B==}. {==OPTION==} Cabe señalar que Dionach no intentó verificar las credenciales, a petición de {==CLIENTNAME==}.
#### Impacto: Alto
Un atacante que dirija con éxito ataques de spear-phishing al personal de {==CLIENTNAME==} podría obtener las credenciales de {==CLIENTNAME==}. Estas credenciales podrían entonces utilizarse para lanzar ataques contra otros sistemas de {==CLIENTNAME==}, como aplicaciones web o conexiones VPN. Adicionalmente, el personal de {==CLIENTNAME==} podría reutilizar las mismas contraseñas en otras cuentas externas a la organización, como correo personal o redes sociales, que también podrían verse comprometidas como resultado de este problema.
#### Probabilidad: Alto
Obtener credenciales válidas que otorguen acceso a sistemas internos es el objetivo último de cualquier ataque de ingeniería social o del lado del cliente. Estos ataques se realizan con regularidad y tienen una alta tasa de éxito. {==OPTION==} Además, las organizaciones del sector público, en particular los organismos gubernamentales, son objetivos de alta prioridad debido al potencial acceso a otros sistemas del sector público o datos personales, que pueden utilizarse para el robo de identidad.
#### Recomendación
Se recomienda que el personal de {==CLIENTNAME==} reciba formación sobre cómo identificar posibles ataques de phishing y sitios web falsos, en particular los diseñados para recolectar credenciales. Se debe instruir al personal de {==CLIENTNAME==} para que nunca ingrese credenciales en un sitio web a menos que este sea de confianza, conocido y presente un certificado digital firmado por una autoridad de certificación (CA) verificada.
