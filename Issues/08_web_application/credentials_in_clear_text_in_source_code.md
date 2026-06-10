---
category: "APP-ATH"
cvss: "TBC"
report_on_external_network_test: true
---
### Credenciales en Texto Claro en el Código Fuente
Se encontraron nombres de usuario y contraseñas en texto claro en el código fuente de {los||el} archivo{||s} {==XML==} listados a continuación. {==OPTION:==} Tenga en cuenta que {estos archivos están||este archivo está} disponible{||s} de forma anónima como se discute en el problema {==XREF==}.

{==URLs==}
```
{==Source Code==}
```

{==OPTION:==} No fue posible utilizar estas credenciales para obtener acceso a sitios web o sistemas dentro del alcance de la prueba de penetración. Sin embargo, estas credenciales podrían ser válidas en otros sistemas de {==CLIENTNAME==} que no están dentro del alcance. Tenga en cuenta que pueden existir otros archivos que contengan contraseñas no listadas anteriormente.
#### Impacto: Alto
Un atacante que obtenga acceso a {estos archivos||este archivo} podría iniciar sesión en otros sistemas o sitios web de {==CLIENTNAME==}. Es común que los usuarios utilicen la misma contraseña para diferentes aplicaciones o sitios web.
#### Probabilidad: Medio
Cualquier usuario {==ROLE:autenticado/anónimo==} puede explotar fácilmente este problema. {==OPTION==} Un atacante anónimo primero necesitaría identificar {los archivos vulnerables||el archivo vulnerable}; esto sería sencillo con una herramienta de fuerza bruta de directorios.
#### Recomendación
Se recomienda eliminar {estos archivos||este archivo} si no {son||es} necesario{||s}. De lo contrario, configurar la aplicación web para que la información sensible no se almacene en texto claro.
