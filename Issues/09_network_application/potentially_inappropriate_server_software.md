---
category: "CNF"
cvss: "N/A"
---
### Software de Servidor Potencialmente Inapropiado
Se identificó que varios servidores dentro de la red de {==CLIENTNAME==} tenían instalado software que no parecía ser necesario para su función y que podría no ser apropiado. Entre los ejemplos de software identificado se incluyen:

 * {==LIST==}

Tenga en cuenta que las listas anteriores no son exhaustivas, y es posible que exista otro software potencialmente innecesario instalado que no fue identificado durante las pruebas.
#### Impacto: Alto
Cada una de estas aplicaciones incrementa la superficie de ataque potencial de los servidores, ya que son objetivos potenciales para ataques remotos y locales. También incrementan la carga administrativa relacionada con el mantenimiento de los niveles de parches de los servidores y proporcionan vías adicionales para la infiltración y exfiltración de datos. {==OPTION==} Tenga en cuenta que parte de este software fue observado desactualizado, como se analiza en la sección {==XREFOldVersionsOfThirdPartySoftware==}.
#### Probabilidad: Bajo
Para que el software instalado sea utilizado para apoyar ataques contra los servidores, debería estar desactualizado o ser conocido como vulnerable a compromisos remotos o locales. {==OPTION==} Además, un atacante necesitaría encontrar una forma de interactuar con el software; por ejemplo, si un administrador estuviera navegando por internet desde el servidor.
#### Recomendación
Se recomienda revisar las funciones previstas de los servidores y asegurarse de que solo esté instalado el software específicamente necesario. Esto podría realizarse mediante el uso de imágenes de construcción de servidores cuidadosamente diseñadas y mantenidas, y monitoreadas mediante herramientas como Microsoft System Centre Configuration Manager (SCCM) y Microsoft System Centre Operations Manager (SCOM). En los casos en que el software se considere necesario, asegurarse de que existan procesos para mantenerlo actualizado con los parches de seguridad necesarios.
