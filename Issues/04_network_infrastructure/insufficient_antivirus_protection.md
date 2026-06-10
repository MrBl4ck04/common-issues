---
category: "MAL"
cvss: "10"
---
### Protección Antivirus Insuficiente
Durante la prueba de penetración interna, se descubrió que frameworks y programas maliciosos de uso común disponibles públicamente, como Metasploit y CrackMapExec, que aprovechan scripts de PowerShell como {==Invoke-Mimikatz.ps1==}, no fueron detectados por el antivirus local. Estas herramientas están orientadas a la escalación de privilegios y funcionaron con éxito debido a que no fueron detectadas por el software antivirus (AV) {==ANTIVIRUS==}.
#### Impacto: Alto
Un atacante que explote este problema podría ejecutar programas maliciosos para escalar privilegios o causar daño operacional a las operaciones de {==CLIENT==} mediante ataques de ransomware.
#### Probabilidad: Alto
Los programas y frameworks disponibles públicamente utilizados para realizar acciones maliciosas son triviales de usar, ya que inyectan código en la memoria de procesos para evadir el AV. Además, como el AV no detecta estas herramientas, los ataques probablemente pasarán desapercibidos durante períodos más prolongados, lo que resultará en un mayor compromiso de la red de {==CLIENT==}.
#### Recomendación
Se recomienda revisar la solución AV actual en uso y garantizar que esté configurada para detectar frameworks y programas maliciosos de uso común disponibles públicamente, con el fin de proteger el sistema local.
