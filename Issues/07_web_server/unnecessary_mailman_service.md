---
category: "{==APP-CNF/NET==}"
cvss: "N/A"
report_on_external_network_test: true
---
### Servicio Mailman Innecesario
El servidor mailman predeterminado es accesible en el siguiente enlace:

{==http://LINK/mailman/listinfo==}
#### Impacto: Bajo
Mailman parece no estar configurado, ya que las acciones de administración resultan en un error.
#### Probabilidad: Medio
Mailman necesitaría estar configurado con buzones de correo, reglas de reenvío, etc. para ser susceptible de abuso, o se necesitarían credenciales de cuenta conocidas, quizás obtenidas explotando otras vulnerabilidades en el sitio web. Entonces sería posible crear nuevas listas de correo, que podrían utilizarse para campañas de phishing o generación de spam.
Sin embargo, es un servicio bien conocido y fácil de detectar.
#### Recomendación
Si mailman no es necesario para la funcionalidad del sitio, eliminarlo; de lo contrario, asegurarse de que el acceso esté restringido.
