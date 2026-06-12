---
category: "APP-ACC"
cvss: "9.1"
report_on_external_network_test: true
---
### Archivos con Información Sensible Accesibles Públicamente en el Servidor Web
La aplicación web expone archivos con información sensible sin requerir autenticación. Un atacante anónimo puede acceder directamente a estos archivos mediante solicitudes HTTP estándar, sin necesidad de credenciales ni autorización. Los archivos identificados contienen {==extractos bancarios / información personal de clientes / documentos internos / contratos / respaldos de base de datos / archivos de configuración==}.

URLs afectadas:
{==LISTOFURLS==}

{==PROOF OF CONCEPT - Include HTTP request/response showing file contents==}
#### Impacto: Crítico
Un atacante podría descargar y utilizar la información sensible expuesta para cometer fraude, robo de identidad, extorsión o venta de datos. La exposición de documentos financieros o información personal puede generar responsabilidades legales y regulatorias significativas para la organización bajo normativas como GDPR o la Ley de Protección de Datos.
#### Probabilidad: Alto
Los archivos son accesibles mediante solicitudes HTTP GET estándar, sin ningún control de acceso. Herramientas automatizadas de escaneo web y buscadores de contenido (como Google Dorks) pueden indexar y revelar la existencia de estos archivos. No se requieren habilidades técnicas especiales para explotarlos.
#### Recomendación
Se recomienda eliminar inmediatamente del directorio público del servidor web todos los archivos que no deban ser accesibles públicamente. Implementar controles de acceso adecuados para cualquier archivo que requiera autenticación previa. Revisar la configuración del servidor web para asegurarse de que el listado de directorios esté deshabilitado. Auditar periódicamente el contenido del webroot para detectar archivos sensibles expuestos inadvertidamente.
