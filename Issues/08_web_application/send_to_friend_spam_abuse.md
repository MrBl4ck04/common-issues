---
category: "BUS"
cvss: "5.8"
report_on_external_network_test: true
---
### Abuso de Spam en Función "Enviar a un Amigo"
La página "enviar a un amigo" permite a un visitante del sitio web enviar un correo electrónico a cualquier dirección de correo arbitraria. Este tipo de funcionalidad suele ser vulnerable al abuso por parte de spammers. En este caso, los campos {==FIELDS permiten cualquier texto y retornos de carro/HTML==} que posibilitan modificar el mensaje del correo para adaptarlo a los fines del spammer. A continuación se muestra un ejemplo de la solicitud y el correo resultante:

{==FORM POST==}
{==EMAIL==}
#### Impacto: Medio
Esto podría afectar la reputación de {==COMPANY==}. El servidor de correo podría ser incluido en listas de bloqueo por organizaciones que utilizan servicios como Spamhaus. Esto impediría la entrega exitosa de correos enviados desde dicho servidor, lo que podría afectar a muchos otros sitios web.
#### Probabilidad: Alto
Los spammers buscan continuamente formularios que envíen correos automáticos para verificar si pueden ser abusados. Este ataque es relativamente sencillo de implementar.
#### Recomendación
Se recomienda restringir la longitud del campo de nombre y permitir únicamente ciertos caracteres, como caracteres alfanuméricos. Se debe añadir un CAPTCHA al formulario de envío a un amigo; una solución posible es el software reCAPTCHA de Google, disponible en la siguiente URL:

[https://www.google.com/recaptcha/intro/index.html]()
