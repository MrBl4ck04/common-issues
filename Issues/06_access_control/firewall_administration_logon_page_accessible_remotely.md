---
category: "{==APP-CNF/CNF==}"
cvss: "5.3"
---
### Página de Inicio de Sesión de Administración del Firewall Accesible Remotamente
{Se identificaron páginas de inicio de sesión||Se identificó una página de inicio de sesión} para la funcionalidad administrativa del dispositivo{||s} firewall en {las siguientes URLs||la siguiente URL}:

{==URL==}
{==SCREENSHOT==}
#### Impacto: Medio
Un atacante que logre obtener credenciales válidas, por ejemplo mediante ingeniería social o un ataque de fuerza bruta, podría tomar el control administrativo del dispositivo firewall.
#### Probabilidad: Medio
La página sería identificada rápidamente; sin embargo, un atacante necesitaría contar con credenciales válidas para poder continuar.
#### Recomendación
Se recomienda evaluar si el acceso remoto a la funcionalidad administrativa del firewall es realmente necesario. En caso afirmativo, considerar aplicar controles de acceso que permitan únicamente rangos de direcciones IP autorizados para acceder a {estas páginas||esta página}. Además, asegurarse de que el acceso administrativo esté protegido con una contraseña compleja que cumpla con la política de seguridad de {==CLIENTNAME==}.
