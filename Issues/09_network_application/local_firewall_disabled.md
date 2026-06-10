---
category: "NET"
cvss: "4.3"
---
### Firewall Local Deshabilitado
La protección del firewall local en servidores y estaciones de trabajo Windows fue observada deshabilitada en toda la red, como se muestra en el siguiente ejemplo:

{==HOSTNAME==}
{==SCREENSHOT==}
#### Impacto: Medio
La ausencia de un firewall local podría exponer los servicios a atacantes internos, facilitando el compromiso de los sistemas y datos de {==CLIENTNAME==}.
#### Probabilidad: Medio
La falta de protección de firewall local sería rápidamente detectada mediante el uso de una herramienta de escaneo de puertos.
#### Recomendación
Se recomienda habilitar el Firewall de Windows internamente o implementar una solución de firewall de terceros. Aunque históricamente el Firewall de Windows ha sido considerado por muchos como de protección relativamente débil, en general se considera preferible a no contar con ningún firewall local, por lo que debería estar habilitado por defecto, excepto cuando sea deshabilitado por soluciones alternativas de endpoint.
