---
category: "APP-CNF"
cvss: "5.8"
report_on_external_network_test: true
---
### Información del Personal Expuesta en el Sitio Web
Se encontraron {direcciones de correo electrónico||nombres||números de teléfono} de miembros del personal en páginas públicas del sitio web. Aunque no se expone información obviamente sensible, la información sobre los miembros del personal es frecuentemente recopilada por atacantes que se preparan para un ataque de ingeniería social.

{==URLs donde se encontró la información==}
#### Impacto: Bajo
Se revela información de uso potencial para un atacante que planea un ataque de ingeniería social. Las direcciones de correo electrónico pueden ser recopiladas automáticamente por spammers y servir como nombres de usuario en algunos sistemas. También pueden ser utilizadas para ataques de phishing dirigidos o para explotar vulnerabilidades de Cross-Site Scripting (XSS) reflejado en el sitio web.
#### Probabilidad: Medio
Estas páginas podrían identificarse rápidamente navegando por el sitio web. Los spammers y atacantes recopilarán estas direcciones de correo electrónico incluso si han sido parcialmente codificadas. Los atacantes frecuentemente intentarán usar estas direcciones como nombres de usuario para autenticarse en sistemas externos.
#### Recomendación
Eliminar información personal innecesaria sobre los miembros del personal del sitio web. Las direcciones de correo electrónico de contacto no deben incluir los nombres de los miembros del personal; en su lugar, considerar el uso de direcciones de correo electrónico genéricas basadas en el rol o la función (por ejemplo, `info@empresa.com` o `soporte@empresa.com`).
