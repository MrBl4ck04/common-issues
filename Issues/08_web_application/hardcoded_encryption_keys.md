---
category: "APP-DAT"
cvss: "3.8"
---
### Claves de Cifrado Embebidas en el Código
La inspección del {==application source code==} identificó varias claves de cifrado embebidas directamente en el código, como se muestra a continuación:

{==FIXME==}
#### Impacto: Medio
Un atacante podría utilizar estas claves para descifrar información sensible o para llevar a cabo ataques adicionales contra la aplicación.
#### Probabilidad: Bajo
Un atacante que obtenga acceso al código fuente de la aplicación identificaría rápidamente estas claves, así como los algoritmos de cifrado con los que se utilizan. {==OPTION==} Sin embargo, se desconoce si estas claves de cifrado están actualmente en uso en la aplicación.
#### Recomendación
Se recomienda no embeber claves directamente en el código de las aplicaciones; en su lugar, deben almacenarse en archivos de configuración o en la base de datos del backend utilizada por la aplicación. Lo ideal es que estas claves se almacenen de forma cifrada.

Si las aplicaciones solo necesitan cifrar datos y no descifrarlos, se recomienda considerar el uso de criptografía de clave pública, de modo que solo la clave pública esté disponible para la aplicación.
