---
category: "APP-CNF"
cvss: "5.3"
---
### Extensiones ISAPI Predeterminadas en Servidores Web Windows IIS
Se descubrieron extensiones IIS predeterminadas, incluyendo el servicio de indexación .IDA y la extensión .printer (IPP), en {los sistemas afectados||el sistema afectado} listados anteriormente.
#### Impacto: Medio
Estas extensiones han tenido varias vulnerabilidades asociadas en el pasado.
#### Probabilidad: Bajo
La explotación requeriría una versión no parcheada del filtro ISAPI. La presencia del servicio de indexación .IDA o del servicio .printer puede indicar frecuentemente la presencia de un servidor web predeterminado sin reforzar.
#### Recomendación
Eliminar las extensiones ISAPI innecesarias y los archivos relacionados de los servidores web IIS como parte del proceso de reforzamiento del servidor web. Esto puede hacerse utilizando la herramienta IIS Lockdown de Microsoft. Ver la siguiente página para más información:

[https://support.microsoft.com/en-gb/kb/325864]()
