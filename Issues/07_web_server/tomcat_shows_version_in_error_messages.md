---
category: "APP-CNF"
cvss: "5.3"
---
### Tomcat Revela la Versión en los Mensajes de Error
Cuando {los servidores web||el servidor web} listados anteriormente encuentran un error en Tomcat, la versión de Tomcat instalada en el servidor se muestra en la página de error:

{==URL + SCREENSHOT==}
#### Impacto: Bajo
Se revela información innecesaria del sistema.
#### Probabilidad: Medio
Generar mensajes de error es una parte estándar de cualquier estrategia de ataque.
#### Recomendación
Restringir los mensajes de error de Tomcat agregando una página de error personalizada y referenciándola en el archivo "web.xml" de la siguiente manera:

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
