---
category: "APP-ATH"
cvss: "5.3"
---
### Imágenes CAPTCHA Bastante Débiles
Las imágenes utilizadas para el mecanismo CAPTCHA implementado no evitarán técnicas avanzadas de OCR automatizado. Existen herramientas comerciales disponibles para descifrar imágenes CAPTCHA. A continuación se muestran imágenes de ejemplo:

{==IMAGES==}
#### Impacto: Medio
{==Un atacante podrá llevar a cabo ataques de denegación de servicio y enviar spam mediante el envío de múltiples correos electrónicos a través del sitio web.==}
#### Probabilidad: Bajo
Un atacante necesitaría estar motivado para atacar a {==CLIENTNAME==} de esta manera.
#### Recomendación
Se recomienda implementar un mecanismo CAPTCHA más sólido. Una solución es el reCAPTCHA de Google. Para más información, consulte las siguientes URLs:

[https://www.owasp.org/index.php/Testing_for_Captcha_(OWASP-AT-012)]()
[https://developers.google.com/recaptcha/docs/v3]()

Tenga en cuenta que, si bien los mecanismos CAPTCHA sólidos sirven como elemento disuasorio contra los ataques de denegación de servicio, los atacantes determinados aún pueden automatizar la resolución de CAPTCHAs empleando técnicas sofisticadas o pagando servicios de resolución de CAPTCHA.
