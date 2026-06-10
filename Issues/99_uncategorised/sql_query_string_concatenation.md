---
category: "CNF"
cvss: "5.3"
---
### Concatenación de Cadenas en Consultas SQL
Se identificaron varias instancias en el código fuente de la aplicación {==APPLICATION==} donde las consultas de base de datos se generaban mediante la concatenación de cadenas con variables obtenidas del usuario de la aplicación. A continuación, se muestra un ejemplo tomado de la clase "{==CLASS==}":

```
{==CODE==}
```

Este tipo de concatenación de cadenas es la causa más común de vulnerabilidades de inyección SQL en las aplicaciones. Tenga en cuenta que pueden existir campos vulnerables que no fueron identificados, ya que la funcionalidad de la aplicación no se probó de manera exhaustiva.
#### Impacto: Alto
Si un usuario de la aplicación puede identificar funcionalidades vulnerables dentro de ella, podría potencialmente comprometer la base de datos de soporte y así obtener acceso a datos sensibles o lanzar ataques adicionales.
#### Probabilidad: Medio
Las consultas con cadenas concatenadas parecen ser el mecanismo estándar para la consulta de bases de datos dentro de la aplicación, y la funcionalidad que llama a estas consultas se utiliza en páginas públicamente accesibles, como {==el sistema de contraseña olvidada==}.
#### Recomendación
Se recomienda revisar el código utilizado por la suite de aplicaciones {==APPLICATION==} y asegurarse de que las comillas simples para las cadenas utilizadas en todas las sentencias SQL estén escapadas y que las sentencias SQL dinámicas sean reemplazadas por conversión de tipos de datos y llamadas a procedimientos almacenados parametrizados donde sea posible.

{==OPTION==} Para PHP, considerar el uso de la biblioteca PDO y sentencias preparadas, como se discute en la siguiente página:

[https://php.net/manual/en/pdo.prepared-statements.php]()
