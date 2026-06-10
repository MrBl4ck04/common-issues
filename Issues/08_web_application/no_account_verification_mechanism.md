---
category: "APP-ATH"
cvss: "3.7"
---
### Sin Mecanismo de Verificación de Cuenta
El sitio web no cuenta con un mecanismo de verificación de cuentas. Por lo tanto, es posible que usuarios maliciosos registren una gran cantidad de cuentas no verificadas utilizando el formulario de registro en la siguiente URL:

{==URL==}

{==OPTION==} Tenga en cuenta que este formulario está protegido por un mecanismo CAPTCHA para prevenir envíos automatizados (véase la sección {==XREF==}), lo que dificulta el registro automático de un gran número de cuentas.
#### Impacto: Medio
Un usuario malicioso podría registrar una gran cantidad de cuentas que podrían llenar la base de datos y dificultar la administración de la aplicación, o causar una denegación de servicio.
#### Probabilidad: Bajo
{==OPTION==} Este problema es difícil de explotar debido a la protección CAPTCHA. Un atacante necesitaría estar suficientemente motivado para atacar a {==CLIENTNAME==} de esta manera.
#### Recomendación
Se recomienda considerar la incorporación de un mecanismo de verificación de cuentas para validar la identidad de los usuarios antes de crear una cuenta en el sitio web. Cuando un usuario se registre con su dirección de correo electrónico, se le debe enviar un enlace con un token generado aleatoriamente que sea válido únicamente por un período fijo, por ejemplo 4 horas. Los usuarios deben seguir dicho enlace antes de poder utilizar su cuenta en el sitio web.

{==OPTION==} Adicionalmente, se recomienda considerar el uso de un mecanismo CAPTCHA efectivo, como se discute en la sección {==XREF==}.
