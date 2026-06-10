---
category: "APP-INJ"
cvss: "TBC"
---
### Validación y Saneamiento de Entrada Insuficientes
Las páginas del sitio web afectado{s||} parecen permitir que casi cualquier carácter sea ingresado en sus campos de formulario y enviado.

{==URL+SCREENSHOT==}

{==OPTION UNENCODED CHARS==} Tenga en cuenta que {==some of==} estos caracteres no fueron codificados, como se muestra a continuación:

{==POC==}

En algunos casos, esto puede dar lugar a fallos graves de seguridad en aplicaciones web, como inyección SQL o cross-site scripting {==OPTION==} (véase la sección {==XREF==}) {==OPTION==}; sin embargo, dichos fallos no fueron identificados durante las pruebas.
#### Impacto: Medio
La falta de validación y saneamiento de entrada puede dar lugar a fallos graves de seguridad basados en inyección, con los cuales un atacante puede intentar obtener información sensible o realizar ataques de ingeniería social contra los usuarios del sitio web. {==OPTION==} Adicionalmente, no se puede garantizar la validez de la información recopilada a través de estos formularios, lo que podría afectar a los procesos de negocio que dependen de dicha información.
#### Probabilidad: Bajo
Este problema es sencillo de identificar inyectando caracteres especiales en los campos de formulario y examinando las respuestas del sitio web{s'||'s}. La falta de saneamiento incentivaría a un atacante a buscar vulnerabilidades adicionales {==OPTION==}; sin embargo, ninguna fue identificada durante las pruebas.
#### Recomendación
Se recomienda garantizar que los datos del formulario sean validados adecuadamente mediante scripts del lado del servidor, de modo que la entrada enviada y procesada sea segura y esperada. Se debe considerar el uso de un enfoque basado en listas de permitidos para asegurar que solo se admitan los caracteres necesarios y que cualquier carácter especial sea codificado antes de ser devuelto por el servidor. Para más información sobre la validación de entradas, consulte lo siguiente:

[https://cheatsheetseries.owasp.org/cheatsheets/Input_Validation_Cheat_Sheet.html]()
