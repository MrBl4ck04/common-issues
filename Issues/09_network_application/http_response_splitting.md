---
category: "APP-CNF"
cvss: "N/A"
---
### División de Respuesta HTTP
El sitio web afectado es vulnerable a la división de respuesta HTTP. Se trata de un ataque indirecto que permite mostrar contenido web arbitrario a una víctima en el contexto del sitio web. Esto se logra añadiendo encabezados personalizados para modificar y dividir las respuestas. Para que un atacante lo explote, la víctima debe visitar un enlace especialmente construido por el atacante, por ejemplo, enviado a la víctima por correo electrónico.

Un ejemplo de URL es el siguiente:

{==URLwithHeaders==}

La respuesta muestra los encabezados falsos insertados:

```
{==Response==}
```

Se puede encontrar más información sobre esta vulnerabilidad en los siguientes enlaces:

[https://www.owasp.org/index.php/HTTP_Response_Splitting]()
#### Impacto: Alto
Esto puede utilizarse para ejecutar un ataque de cross-site scripting o un ataque de envenenamiento de caché web.
#### Probabilidad: Bajo
Esta vulnerabilidad sería difícil de explotar y requeriría un cierto nivel de experiencia.
#### Recomendación
Se recomienda sanear todos los datos proporcionados por el usuario o codificar correctamente la salida en los encabezados HTTP que de otro modo serían visibles para los usuarios, con el fin de prevenir la inyección de secuencias de retorno de carro.
