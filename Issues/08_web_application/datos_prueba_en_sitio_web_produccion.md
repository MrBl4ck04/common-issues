---
category: "APP-CNF"
cvss: "5.3"
report_on_external_network_test: true
---
### Datos de Prueba en Sitio Web en Producción
Se encontraron datos y/o páginas de prueba en el sitio web de producción. Estos elementos son accesibles públicamente y no deberían estar presentes en un entorno productivo.

{==URLs o rutas donde se encontraron los datos o páginas de prueba==}
#### Impacto: Bajo
Si bien no se encontró información sensible directamente expuesta, las páginas y datos de prueba son una fuente común de vulnerabilidades y revelan información sobre la estructura interna del sitio web que podría ser útil para un atacante.
#### Probabilidad: Medio
Los datos de prueba y las páginas de prueba son fáciles de descubrir adivinando nombres de archivo comunes o mediante escaneo automatizado. Muchos escáneres de vulnerabilidades buscan activamente este tipo de contenido.
#### Recomendación
Eliminar todos los datos de prueba del servidor web de producción y revisar los procedimientos de control de cambios para asegurar que los datos y páginas de prueba no se utilicen ni se mantengan en entornos productivos. Implementar un proceso de revisión antes de cada despliegue que verifique que no se incluye contenido de desarrollo.
