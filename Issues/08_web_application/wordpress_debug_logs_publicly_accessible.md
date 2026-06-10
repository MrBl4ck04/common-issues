---
category: "APP-CNF"
cvss: "N/A"
---
### Registros de Depuración de WordPress Accesibles Públicamente
Se encontró que el archivo "debug.log" de WordPress es accesible públicamente en el sitio web afectado{s||} a través de la siguiente URL:

{==URL==}
```
{==debug.log CONTENT==}
```
#### Impacto: Medio
Las rutas internas del sistema están expuestas innecesariamente. Aunque esta información de forma aislada puede no ser significativa, la acumulación de información sobre sistemas internos puede ayudar a un atacante a formular una estrategia de ataque.
#### Probabilidad: Bajo
Las páginas de depuración y registro son sencillas de descubrir adivinando nombres de archivos y extensiones comunes, o utilizando herramientas de escaneo de sitios web.
#### Recomendación
Se recomienda deshabilitar la depuración de WordPress cambiando la siguiente línea en el archivo "wp-config.php":

```
define( 'WP_DEBUG_LOG', false );
```

Puede encontrar más información en la siguiente URL:

[https://developer.wordpress.org/advanced-administration/debug/debug-wordpress/]()
