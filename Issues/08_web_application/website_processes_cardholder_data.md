---
category: "APP-DAT"
cvss: "N/A"
---
### El Sitio Web Procesa Datos de Titulares de Tarjetas
El sitio web afectado{s||} permite a los usuarios pagar por {==items==} utilizando tarjetas de crédito o débito. {==OPTION==} El usuario envía todos los detalles de su tarjeta, incluyendo el código de seguridad (CV2), al sitio web{s||}, que luego los transmite a la pasarela de pago. Esto permitiría a un atacante que comprometa el sitio web{s||} robar directamente los datos de los titulares de tarjetas, ya sea modificando el script de procesamiento de pagos o si los detalles se almacenan en la base de datos. Estas acciones no serían visibles para el usuario. {==OPTION==} Aunque los datos de la tarjeta no se envían al sitio web{s||}, el formulario en el que el usuario ingresa estos datos es generado por el sitio web{s||}. Esto permitiría a un atacante que comprometa el sitio web{s||} robar los datos de la tarjeta, por ejemplo, insertando JavaScript malicioso en el formulario de pago.

{==URL==}
{==SCREENSHOT==}
#### Impacto: Medio
Un atacante que comprometa el sitio web{s||} podría modificar las páginas de pago, lo que le permitiría robar datos de titulares de tarjetas de los clientes que realicen compras. Esto podría resultar en sanciones económicas para {==CLIENTNAME==}, así como daños a la reputación si la brecha se hiciera pública. La presencia de datos de titulares de tarjetas también incrementa considerablemente el trabajo necesario para que el sitio cumpla con PCI DSS.
#### Probabilidad: Medio
Un atacante necesitaría comprometer el sitio web{s||} para obtener datos de titulares de tarjetas; sin embargo, su presencia incrementa considerablemente el atractivo del sitio web{s||} como objetivo debido al incentivo financiero de comprometerlo.
#### Recomendación
Se recomienda procesar los pagos siempre que sea posible utilizando un IFRAME hacia una pasarela de pago, o redirigiendo al visitante al sitio web de la pasarela de pago, de modo que nunca se envíen datos de titulares de tarjetas al servidor. Tenga en cuenta que cualquier redirección debe realizarse utilizando las funciones de seguridad de la pasarela de pago, como la firma de la transacción o el uso de un hash seguro, para evitar la manipulación de pagos.

El siguiente documento del PCI Security Standards Council proporciona las mejores prácticas para proteger sitios de comercio electrónico:

[https://www.pcisecuritystandards.org/pdfs/best_practices_securing_ecommerce.pdf]()
