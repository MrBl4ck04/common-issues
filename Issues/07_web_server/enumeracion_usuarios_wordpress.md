---
category: "APP-CNF"
cvss: "5.3"
report_on_external_network_test: true
---
### Enumeración de Usuarios de WordPress
La aplicación WordPress permite la enumeración de usuarios válidos a través de múltiples vectores. El generador RSS y el directorio feed público incluyen metadatos de autor o información vinculada al autor que revelan slugs o nombres de usuarios existentes. Adicionalmente, es posible enumerar usuarios en base a las respuestas del formulario de inicio de sesión, que diferencia entre credenciales incorrectas para usuarios válidos e inválidos.

Los vectores identificados incluyen:

- Feed RSS: `{==URL==}/feed/`
- Formulario de login: `{==URL==}/wp-login.php`
- Parámetro de autor: `{==URL==}/?author=1`
#### Impacto: Medio
Un atacante podría obtener nombres de usuario válidos sin estar autenticado, lo que minimiza la dificultad de realizar ataques de fuerza bruta, password guessing o phishing basados en los nombres de usuario obtenidos. Incluso si solo obtiene nombres de autor (slugs), podría identificar usuarios administrativos o con privilegios elevados y comprometer su confidencialidad.
#### Probabilidad: Alto
Es relativamente fácil detectar esta falla. Los feeds RSS suelen ser públicos y muchos plugins o temas no filtran la información de autor. Además, herramientas automáticas escanean feeds buscando metadatos que filtren usernames.
#### Recomendación
- Ocultar metadatos de autor en el RSS eliminando etiquetas como `<dc:creator>` o enlaces al autor, ya sea mediante un plugin, filtros en `functions.php` o reglas de servidor/WAF.
- Bloquear peticiones de enumeración mediante `.htaccess`.
- Modificar el mensaje por defecto al insertar un usuario inválido o contraseña incorrecta por un mensaje genérico, como "El usuario o la contraseña son incorrectos".
- Considerar el uso de plugins de seguridad para WordPress que deshabiliten la enumeración de usuarios.
