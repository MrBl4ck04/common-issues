---
category: "APP-ATH"
cvss: "3.1"
---
### Identificador de Sesión en las URLs del Sitio Web
El sitio web afectado incluye el identificador de sesión en algunas URLs, como se muestra a continuación:

{==http://url?sessionid=FIXME==}
{==SCREENSHOT==}
#### Impacto: Medio
Un atacante local podría visualizar estas URLs, por ejemplo, si se encuentran guardadas en el historial del navegador. Esto le daría acceso a información confidencial dependiendo del rol de la víctima.
#### Probabilidad: Bajo
Un atacante necesitará obtener acceso local al equipo de la víctima, acceso a un servidor o a un servidor proxy que pueda haber registrado la URL, o podría interceptar el tráfico al cruzar una red compartida.
#### Recomendación
Se recomienda no incluir el identificador de sesión en las URLs; este debe almacenarse únicamente en una cookie protegida con los atributos "Secure", "HttpOnly" y "SameSite".
