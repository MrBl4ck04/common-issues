---
category: "CNF"
cvss: "5.3"
---
### El Banner SMTP Muestra la Versión
El servidor{s||} SMTP afectado show{s||} la versión de {==SOFTWARE NAME==} instalada, como se muestra a continuación.

{==IP ADDRESS==}
{==BANNER==}
#### Impacto: Bajo
La información de versión puede ser útil para un atacante al buscar vulnerabilidades. Se expone información innecesaria del sistema.
#### Probabilidad: Medio
Esta información se presenta en los encabezados del banner de bienvenida, por lo que un simple escaneo o captura de banner obtendría esta información.
#### Recomendación
Se recomienda especificar un banner de bienvenida personalizado que no incluya información de versión.

{==OPTION GENERIC==} Consulte la documentación de {==SOFTWARE NAME==} para obtener información sobre cómo modificar el banner SMTP devuelto por el servidor.

{==OPTION EXIM==} Edite el parámetro "smtp_banner" en el archivo de configuración "exim.conf".

{==OPTION MailMarshall==} Consulte la siguiente URL para obtener detalles sobre cómo modificar el banner en MailMarshall:

[https://www3.trustwave.com/support/kb/article.aspx?id=10436]()

{==OPTION IF MICROSOFT==} Consulte el siguiente artículo para obtener más información.

[https://docs.microsoft.com/en-gb/powershell/module/exchange/set-receiveconnector]()
