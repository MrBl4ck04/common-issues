---
category: "PRC"
cvss: "4.7"
---
### Contraseñas y Hashes de Contraseñas Disponibles en Línea
Se encontraron en línea contraseñas y password hashes de cuentas con dominios "{==CLIENTDOMAIN==}" en sus nombres de usuario, incluyendo muchos indexados por motores de búsqueda como Google o Bing. La siguiente información fue extraída de documentos de acceso público mediante la siguiente consulta de Google, así como la navegación por los sitios web resultantes:

"{==CLIENTDOMAIN==}" (site:siph0n.net OR site:skidpaste.org OR site:pastebin.com)

A continuación se muestran ejemplos de contraseñas y password hashes. Nótese que las contraseñas y password hashes han sido enmascarados.

{==URL==}
```
FILE CONTENT
```

Adicionalmente, las direcciones de correo electrónico listadas a continuación fueron identificadas como "comprometidas", en el sentido de que aparecen en diversas bases de datos filtradas en Internet, tales como las indexadas por [https://haveibeenpwned.com](). Las bases de datos filtradas típicamente incluyen contraseñas en texto claro o hasheadas, aunque no existe garantía de que la contraseña asociada sea auténtica o siga siendo válida. Cabe señalar que las direcciones de correo listadas a continuación fueron utilizadas para registrarse en sitios web que no son de la organización. No existe evidencia que sugiera que las contraseñas asociadas a estas direcciones se utilicen en sistemas de {==CLIENTNAME==}.

{==USE HAVEIBEENPWNED API TO RETIREVE LIST OF EMAIL ADDRESSES FOUND IN LEAKS==}
#### Impacto: Medio
Se exponen nombres de usuario, direcciones de correo electrónico, contraseñas y password hashes. {==OPTION_IF_CREDS_WORKED==} {==INCREASE TO HIGH==} Un atacante puede autenticarse en sistemas de {==CLIENTNAME==} con las credenciales filtradas. {==OPTION_IF_NOT_TESTED==} Nótese que Dionach no intentó autenticarse en sistemas de {==CLIENTNAME==} con las credenciales descubiertas, por lo que se desconoce si estas credenciales son válidas.
#### Probabilidad: Alto
Esta información puede recopilarse fácilmente mediante una consulta cuidadosamente elaborada en Google o buscando en sitios web conocidos que contienen bases de datos de credenciales filtradas. {==OPTION_IF_MFA==} {==REDUCE TO MEDIUM==} Dionach no pudo autenticarse en sistemas de {==CLIENTNAME==} debido a que la autenticación multifactor está implementada.
#### Recomendación
Es prácticamente imposible eliminar este tipo de información de todas las fuentes de Internet. En su lugar, se recomienda asegurarse de que los usuarios afectados cambien sus contraseñas de inmediato. Adicionalmente, se sugiere monitorear las filtraciones de contraseñas para las direcciones de correo electrónico que contengan dominios específicos de la organización. La funcionalidad "Domain Search" en la siguiente URL proporciona notificaciones cuando se encuentran coincidencias:

[https://haveibeenpwned.com/DomainSearch]()

Se recomienda agregar un requisito en la política de uso de redes sociales o Internet que establezca que los nombres de usuario y direcciones de correo de {==CLIENTNAME==} no deben utilizarse en sitios web de terceros.

Finalmente, se recomienda asegurarse de que todos los portales de inicio de sesión expuestos externamente tengan autenticación multifactor implementada.
