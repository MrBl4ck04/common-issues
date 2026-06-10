---
category: "APP-INJ"
cvss: "4.7"
report_on_external_network_test: true
---
### Inyección de Fórmulas CSV
{Los formularios en las URLs a continuación permiten||El formulario en la URL a continuación permite} a los usuarios inyectar fórmulas CSV en sus campos, como se muestra:

{==SCREENSHOT==}

{==Los administradores==} pueden entonces exportar los datos del formulario, incluido el contenido inyectado, a un archivo CSV utilizando la funcionalidad en la siguiente URL:

{==URL==}

Si el usuario abre el archivo en Microsoft Excel, el archivo ejecutará un comando del sistema operativo para {==abrir la calculadora de Windows==}, como se muestra a continuación:

{==SCREENSHOT==}

Tenga en cuenta que las versiones de Excel actualmente compatibles ejecutarán el comando solo si la seguridad de Dynamic Data Exchange (DDE) ha sido reducida. Para obtener más información sobre los cambios en la seguridad de DDE, consulte el siguiente aviso:

[https://docs.microsoft.com/en-gb/security-updates/securityadvisories/2017/4053440]()
#### Impacto: Medio
{==OPTION (increase impact if mass targeting other users is possible)==} Un atacante podría dirigirse a los usuarios del sitio web inyectando fórmulas CSV maliciosas en {los||el} formulario{||s} anteriores. Esto podría usarse para distribuir malware o recolectar información sensible, lo que afectaría la reputación de {==CLIENTNAME==}. {==OPTION (increase impact if the export is used by client staff)==} Si un atacante logra comprometer la estación de trabajo de un administrador con este ataque, podría permitirle obtener un punto de apoyo en la red interna de {==CLIENTNAME==}.
#### Probabilidad: Bajo
Este ataque implica un elemento de ingeniería social, ya que la víctima necesitaría aceptar una serie de advertencias de seguridad para que el exploit tenga éxito. Sin embargo, dado que el archivo CSV exportado proviene del sitio web {==WEBSITE NAME==}, es probable que la víctima confíe en el contenido del archivo exportado e ignore cualquier advertencia de seguridad.

Adicionalmente, la víctima necesitaría tener instalada una versión antigua o configurada de forma insegura de Microsoft Excel o software similar para que el exploit se ejecute. Tenga en cuenta que el antivirus o ciertas configuraciones de la estación de trabajo pueden impedir que los payloads maliciosos se ejecuten incluso si el usuario ha aceptado todas las advertencias de seguridad.
#### Recomendación
Se recomienda validar los datos ingresados en los campos del formulario mediante controles del lado del servidor {==XREF INSUFFICIENT DATA VALIDATION==}. Si es posible, utilizar un enfoque de lista blanca para permitir únicamente los caracteres necesarios. Como mínimo, asegurarse de que los datos proporcionados por el usuario no comiencen con uno de los siguientes símbolos:

 * Arroba (@)
 * Igual (=)
 * Menos (-)
 * Más (+)

Puede encontrarse más información sobre este ataque en la siguiente URL:

[https://owasp.org/www-community/attacks/CSV_Injection]()
