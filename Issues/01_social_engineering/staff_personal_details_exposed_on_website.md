---
category: "PRC"
cvss: "5.8"
---
### Información Personal del Personal Expuesta en el Sitio Web
Se encontraron {==Nombres, direcciones de correo electrónico y fotografías==} de miembros del personal en la{s||} siguiente{s||} página{s||} del sitio web:

{==URL==}

Si bien {==no se expone información evidentemente sensible==}, la información sobre los miembros del personal es frecuentemente recopilada por atacantes que preparan un ataque de ingeniería social.
#### Impacto: Bajo
Se revela información de potencial utilidad para un atacante que planifique un ataque de ingeniería social. {==OPTION==} Las direcciones de correo electrónico por sí solas proporcionan información limitada, sin embargo serán recopiladas automáticamente por spammers. También sirven como nombres de usuario en algunos sitios web. Las direcciones de correo recopiladas pueden utilizarse para ataques de phishing dirigidos y para explotar vulnerabilidades de cross-site scripting reflejado en el sitio web {==(ver sección XREFrxss)==}.
#### Probabilidad: Medio
{==OPTION==} {Estas páginas||Esta página} podrían identificarse rápidamente navegando por el sitio web. {==OPTION==} Los spammers recopilarán estas direcciones de correo electrónico, incluso si han sido codificadas. Los atacantes intentarán frecuentemente utilizar las direcciones de correo como nombres de usuario para autenticarse en sistemas expuestos externamente.
#### Recomendación
Se recomienda considerar la eliminación de información personal innecesaria sobre los miembros del personal del sitio web. Las direcciones de correo electrónico de contacto no deberían incluir los nombres de los empleados; en su lugar, se sugiere cambiarlas por direcciones genéricas basadas en rol o función. Para dificultar la acción de los spammers, se recomienda codificar o fragmentar las direcciones de correo mostradas mediante JavaScript. La siguiente discusión en StackOverflow contiene diversas técnicas que pueden utilizarse. Cabe señalar que los spammers aún podrían obtener las direcciones de correo, y que el uso de estos métodos puede reducir la accesibilidad del sitio web.

[https://stackoverflow.com/questions/483212/effective-method-to-hide-email-from-spam-bots]()
