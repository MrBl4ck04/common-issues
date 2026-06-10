---
category: "CNF"
cvss: "N/A"
---
### No Se Han Configurado Reglas de Alerta en el Portal de Azure
Una revisión del portal de Azure determinó que no se habían configurado reglas de alerta para el portal, ni para ninguna de las cuentas de almacenamiento o service buses, como se muestra en la siguiente captura de pantalla:

{==XREF_SCREENSHOT==}
#### Impacto: Medio
Aunque la plataforma de Azure puede proporcionar algunas alertas predeterminadas, es probable que no sean adecuadas para el entorno de {==CLIENTNAME_ENVIRONMENT==}. En consecuencia, los problemas de seguridad o disponibilidad que afecten a los sistemas podrían no identificarse de forma oportuna, lo que podría resultar en interrupciones del servicio.
#### Probabilidad: Bajo
Es posible que se utilicen otros sistemas de monitoreo en lugar de las alertas integradas de Azure, incluso dentro del entorno alojado.
#### Recomendación
Se recomienda considerar la configuración de alertas en los sistemas clave, especialmente los del entorno de {==production|staging|dev==}, para que los problemas puedan ser identificados y resueltos rápidamente por el personal correspondiente.
