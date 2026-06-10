---
category: "APP-CNF"
cvss: "5.3"
---
### Mensajes de Error de JBoss Revelan la Versión
Cuando se produce un error en JBoss, se muestra la versión de JBoss instalada en el servidor:

{==URL==}
{==SCREENSHOT==}
#### Impacto: Bajo
Se revela información innecesaria del sistema.
#### Probabilidad: Medio
Generar mensajes de error es una parte estándar de cualquier estrategia de ataque.
#### Recomendación
Crear páginas de error personalizadas y referenciarlas en el archivo web.xml de la siguiente manera:

```
<error-page>
  <error-code>500</error-code>
  <location>/server_error.html</location>
</error-page>
<error-page>
  <error-code>404</error-code>
  <location>/file_not_found.html</location>
</error-page>
```
