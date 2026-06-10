---
category: "APP-CNF"
cvss: "5.3"
report_on_external_network_test: true
---
### Outlook Web Access Permite la Enumeración de Nombres de Usuario
La página de Outlook Web Access (OWA) en {==URL==} revela si los nombres de usuario existen en Active Directory (AD) basándose en los tiempos de respuesta. Por lo tanto, un atacante puede adivinar o aplicar fuerza bruta sobre una serie de cuentas para enumerar usuarios válidos, los cuales podrían usarse posteriormente en un ataque de fuerza bruta o de rociado de contraseñas, por ejemplo contra este u otros portales en línea.

Cuando se realiza un inicio de sesión en OWA a través de la página anterior, se envía la siguiente solicitud POST al servidor.

{==Truncated POST request==}

Cuando un nombre de usuario es válido, el servidor puede determinar rápidamente que la contraseña suministrada es incorrecta. Sin embargo, cuando un nombre de usuario no es válido, el servidor tarda significativamente más en responder. Al observar esta diferencia en el tiempo de respuesta, es posible determinar si una cuenta existe en el AD.

La siguiente imagen muestra la diferencia en el tiempo de respuesta en milisegundos entre una solicitud de inicio de sesión para cuentas válidas como {==example valid account==} y cuentas inválidas o deshabilitadas como {==example invalid account==}.

{==Screenshot clearly showing response time for valid/invalid account==}

Se descubrieron los siguientes nombres de usuario de dominio válidos:

{==Table of usernames==}

Nótese que los nombres de empleados utilizados durante las pruebas se obtuvieron de fuentes públicas como LinkedIn{==OPTION: y el directorio público de empleados encontrado en el sitio web en URL==}. Un atacante normalmente intentaría convertirlos en nombres de dominio válidos probando diferentes formatos comunes como "nombre.apellido".
#### Impacto: Medio
Un atacante podría extraer múltiples nombres de usuario y utilizarlos para intentar ataques de fuerza bruta contra cualquier portal de autenticación integrado con AD expuesto externamente, como Outlook Web Access. Un atacante también podría usar los nombres de cuentas para montar un ataque de phishing. Si los usuarios utilizan contraseñas débiles, podría dar a un atacante acceso a sus correos electrónicos, así como proporcionar un punto de entrada inicial a la red. Además, un atacante podría usar esta cuenta para lanzar campañas de phishing que parecerían originarse desde una cuenta de correo interno.
#### Probabilidad: Medio
Un atacante puede usar una herramienta de ataque automatizado para ejecutar un ataque de fuerza bruta o de diccionario contra la página de Outlook Web Access para encontrar nombres de usuario de dominio válidos. Además, muchos nombres pueden encontrarse en sitios web públicos como LinkedIn.
#### Recomendación
Actualmente, Microsoft no tiene planes para abordar este problema. Realizar una evaluación de riesgos para determinar si el potencial de enumerar nombres de usuario válidos es un riesgo aceptado por la organización. Nótese que las versiones alojadas en la nube de Office 365 no presentan actualmente este problema.

Monitorear el portal de Outlook Web Access en busca de múltiples intentos fallidos de inicio de sesión y actividad de rociado de contraseñas.

Además, asegurarse de que los servicios expuestos externamente como Outlook Web Access utilicen autenticación multifactor, que exista una política de contraseñas sólida y que el tráfico SMB saliente en el puerto 445 esté bloqueado.

{==OPTION:==} Considerar eliminar o restringir los directorios de empleados disponibles públicamente, ya que son una fuente útil para los atacantes que realizan ataques de ingeniería social y adivinación de contraseñas.

{==OPTION IF metadata:==} Analizar cualquier documento disponible públicamente que pueda exponer información innecesaria a través de metadatos. Además, implementar una política para eliminar los metadatos de cualquier documento que vaya a estar disponible públicamente.
