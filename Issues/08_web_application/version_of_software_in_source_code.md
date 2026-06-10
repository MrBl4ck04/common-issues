---
category: "APP-CNF"
cvss: "5.3"
report_on_external_network_test: true
---
### Versión del Software Expuesta en el Código Fuente
El sitio web afectado muestra la versión de {==Software==} en uso en el código fuente HTML de la página web:

{==URL==}
```
{==Example:==}
{==<!-- FrontPage Configuration Information==}
{==    FPVersion="5.0.2.6790"==}
```
#### Impacto: Bajo
La información de versión puede ser útil para un atacante al buscar vulnerabilidades. Se expone información innecesaria del sistema.
#### Probabilidad: Medio
Esta información está presente en el código fuente HTML de la página web, por lo que es sencilla de identificar.
#### Recomendación
Se recomienda eliminar esta información del código fuente HTML de la página web.
