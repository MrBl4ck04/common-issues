---
category: "APP-CNF"
cvss: "5.3"
---
### Extensiones de Servidor FrontPage Habilitadas
{Los servidores web||El servidor web} listados anteriormente tienen las Extensiones de Servidor FrontPage habilitadas. Estas extensiones permiten a los desarrolladores y administradores web modificar el contenido web desde una ubicación remota. Si bien esto es un escenario bastante común en una red de área local interna, las Extensiones de Servidor FrontPage no deberían estar disponibles para usuarios anónimos a través de Internet (ni de ninguna otra red de terceros no confiable).
#### Impacto: Medio
En el peor de los casos, las Extensiones de Servidor FrontPage pueden permitir acceso completo y sin restricciones al sitio web, además de revelar información innecesaria del sistema.
#### Probabilidad: Bajo
No fue posible explotar esta vulnerabilidad y obtener acceso no autorizado al servidor web durante el transcurso de la prueba. Sin embargo, se extrajo fácilmente información innecesaria sobre el usuario anónimo. Las firmas visibles de las Extensiones de Servidor FrontPage pueden dar la impresión de una instalación predeterminada sin reforzar y atraer el interés de un posible atacante.
#### Recomendación
Deshabilitar las Extensiones de Servidor FrontPage en el servidor web.
