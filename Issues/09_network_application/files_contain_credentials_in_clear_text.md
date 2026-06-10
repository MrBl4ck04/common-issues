---
category: "PRV"
cvss: "8.8"
---
### Archivos con Credenciales en Texto Claro
Una revisión de los recursos compartidos disponibles para el usuario de dominio "{==USER==}" reveló varios archivos que contienen credenciales y otra información potencialmente sensible del sistema {==such as connection strings==} en texto claro. A continuación se muestran algunos ejemplos con las contraseñas enmascaradas donde corresponde. Cabe señalar que pueden existir otros archivos, no identificados durante las pruebas, que también contengan credenciales en texto claro.

{==EXAMPLES==}
#### Impacto: Alto
Cualquier persona que obtenga estas credenciales podría utilizarlas para autenticarse en otros sistemas. Un atacante también probaría las contraseñas obtenidas en otras cuentas de usuario para intentar escalar privilegios o acceder a datos sensibles.
#### Probabilidad: Alto
Estas credenciales serían identificadas mediante la inspección manual de los recursos compartidos de red disponibles (véase la sección {==XREF==}).
#### Recomendación
Se recomienda asegurarse de que los archivos con credenciales en texto claro se creen únicamente cuando sea absolutamente necesario, y que se almacenen de forma segura para evitar su divulgación. {==OPTIONConnectionString==} Donde sea posible, considere utilizar autenticación integrada de Windows en lugar de autenticación en modo mixto (véase la sección {==XREFMixedModeAuth==}) para evitar la necesidad de almacenar credenciales en cadenas de conexión.

También se recomienda realizar revisiones periódicas de los recursos compartidos de red para asegurarse de que no se almacene contenido sensible de forma inadecuada. El siguiente enlace proporciona directrices sobre cómo encontrar información sensible en recursos compartidos de archivos:

[https://www.dionach.com/blog/discovering-sensitive-information-in-file-shares]()
