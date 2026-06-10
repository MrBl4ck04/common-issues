---
category: "APP-INJ"
cvss: "6.1"
---
### Inyección HTML/URL en Correos Electrónicos
El sitio web en {==URL==} envía correos electrónicos automatizados a los usuarios {==siempre que realizan acciones, como restablecer su contraseña==}. Al incluir contenido especialmente diseñado en los campos vulnerables, es posible inyectar {==OPTION HTML/text==} personalizado en los correos electrónicos generados automáticamente por el sitio web. {==IF URL injection only: ==} Aunque la entrada del usuario está restringida, las debilidades en la validación de datos (véase la sección {==XREF==}) permiten a un usuario {==proporcionar un nombre de dominio como parte de la entrada, que la mayoría de los clientes de correo electrónico modernos convertirán en un hipervínculo==}.

{==As shown in the proof of concept example below, an attacker can inject FIXME==}

La víctima recibirá entonces el siguiente correo electrónico:

{==XREF SCREENSHOT==}

Como resultado, un atacante podría llevar a cabo ataques de ingeniería social contra el personal de {==CLIENTNAME==} o los visitantes del sitio web.

{==OPTION==} Tenga en cuenta que, dado que no existe un mecanismo CAPTCHA en el formulario web (véase la sección {==XREF==}), un atacante puede utilizar scripts automatizados que atacarán un gran número de direcciones de correo electrónico.
#### Impacto: Alto
Un atacante podría dirigirse al personal de {==CLIENTNAME==} y a los usuarios del sitio web incluyendo contenido de phishing en los correos electrónicos en un intento de comprometer sus credenciales u otra información sensible. Un atacante también podría explotar este problema para incluir contenido abusivo o spam en correos electrónicos automatizados. Dado que los correos electrónicos se envían desde el servidor de correo de {==CLIENTNAME's==}, esto podría resultar en daño a la reputación o en que los servidores de {==CLIENTNAME's==} sean incluidos en listas negras.
#### Probabilidad: Medio
Este problema sería rápidamente identificado por un atacante; sin embargo, para dirigirse a los usuarios del sitio web, un atacante necesitaría conocer las direcciones de correo electrónico de los usuarios {==(véase la sección XREFUSERENUM)==} y esto también requeriría un elemento de ingeniería social para un ataque de phishing exitoso. {==IF HTML injection==} Debido a que un atacante puede controlar completamente el diseño HTML del correo electrónico generado, la probabilidad de que dicho ataque tenga éxito sería mayor. {==IF URL Injection only==} Explotar este problema sería difícil, ya que inyectar {==URLs y texto arbitrarios==} interrumpirá el flujo lógico del correo electrónico y el correo electrónico puede parecer sospechoso a la víctima.
#### Recomendación
Se recomienda codificar todos los campos al mostrarlos de cualquier manera, incluyendo correos electrónicos y páginas web. Revisar la validación de entrada del usuario para los datos ingresados en los correos electrónicos automatizados, con el fin de asegurar que los valores ingresados sean realistas, estén dentro de los límites requeridos y solo permitan caracteres aceptables.

Tenga en cuenta que los clientes de correo electrónico modernos convierten los nombres de dominio y las direcciones IP en hipervínculos, por lo que es importante que la validación esté implementada y sea consistente, bloqueando entradas potencialmente peligrosas, como nombres de dominio.

{==OPTION==} Adicionalmente, considerar el uso de un mecanismo CAPTCHA eficaz (véase la sección {==XREF==}).
