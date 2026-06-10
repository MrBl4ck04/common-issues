---
category: "UPD"
cvss: "5.3"
---
### Actualización de Seguridad Ausente para ASP.NET Padding Oracle
El análisis automatizado sugiere que el sistema{s||} afectado{s||} podría estar faltando la actualización de seguridad MS10-070, que aborda una debilidad en el framework ASP.NET. Esta debilidad, relacionada con el mecanismo mediante el cual el framework crea parámetros de URL cifrados, podría permitir a un atacante acceder directamente a archivos sensibles de la aplicación web, como el archivo de configuración "web.config", que normalmente no sería accesible.

{==OPTION==} Cabe señalar que Dionach no pudo verificar ni explotar esta vulnerabilidad durante las pruebas, y que las herramientas automatizadas son propensas a falsos positivos. Por lo tanto, es posible que este problema no sea válido.
#### Impacto: Alto
Si un atacante envía una cantidad suficiente de solicitudes especialmente diseñadas al servidor web, puede obtener la clave de cifrado del servidor. Esta clave podría entonces utilizarse para solicitar contenido sensible que de otra forma no sería accesible.
#### Probabilidad: Bajo
Si bien esta vulnerabilidad está ampliamente documentada y es bien conocida, su explotación generalmente requiere el envío de un gran número de solicitudes diseñadas al servidor web y un alto nivel de habilidad técnica.
#### Recomendación
Se recomienda revisar la configuración del servidor web y asegurarse de que todas las actualizaciones de seguridad relevantes estén instaladas. El boletín de seguridad en la siguiente URL proporciona más información sobre esta vulnerabilidad en particular:

[https://docs.microsoft.com/en-gb/security-updates/SecurityBulletins/2010/ms10-070]()
