---
category: "APP-INJ"
cvss: "10.0"
report_on_external_network_test: true
---
### Inyección de Código mediante Uso Inseguro de eval()
La aplicación incorpora datos controlados por el usuario directamente como argumentos de la función `eval()` (o equivalente en el lenguaje del servidor) sin validación ni sanitización. Un atacante puede enviar código malicioso en los parámetros afectados, el cual será interpretado y ejecutado por el intérprete de {==JavaScript / XBasic / Python / PHP==} del servidor, resultando en ejecución remota de código con los privilegios del proceso de la aplicación.

Parámetros afectados:
{==LISTOFPARAMETERS==}

{==PROOF OF CONCEPT - Include payload and server response demonstrating code execution==}
#### Impacto: Crítico
Un atacante podría ejecutar comandos arbitrarios del sistema operativo en el servidor, leer o modificar cualquier archivo accesible por el proceso de la aplicación, extraer datos sensibles de la base de datos, establecer acceso persistente al servidor y utilizarlo como punto de pivote para comprometer otros sistemas de la red interna.
#### Probabilidad: Alto
La inyección de código mediante `eval()` con entrada de usuario no sanitizada es trivialmente explotable. No se requieren herramientas especializadas: un navegador web o un proxy de interceptación como Burp Suite son suficientes. La vulnerabilidad puede ser detectada por escáneres automáticos de seguridad web, lo que la expone a actores maliciosos automatizados.
#### Recomendación
Se recomienda eliminar el uso de `eval()` con datos de entrada de usuario. En caso de ser estrictamente necesaria la evaluación dinámica de código, implementar una lista blanca estricta de expresiones permitidas y rechazar cualquier entrada que no se ajuste a ella. Revisar todo el código de la aplicación en busca de patrones similares. Aplicar el principio de mínimo privilegio al proceso de la aplicación para limitar el daño en caso de explotación.
