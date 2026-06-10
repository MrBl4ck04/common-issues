---
category: "APP-DAT"
cvss: "5.3"
report_on_external_network_test: true
---
### Filtración de Información en Archivos .DS_Store
{Los servidores web afectados||El servidor web afectado} {contienen||contiene} varios archivos ".DS_Store". Estos son archivos especiales utilizados por el sistema operativo macOS para almacenar atributos personalizados de su carpeta contenedora, como la posición de los íconos o la elección de una imagen de fondo. Esta información revela una lista de archivos y directorios que pueden existir en el servidor web, a los cuales un atacante puede intentar acceder, como se muestra a continuación.

{==URL==}
```
CONTENTS
```
#### Impacto: Bajo
Se expone información innecesaria del sistema que podría revelar información sensible o ayudar a un atacante a identificar vulnerabilidades adicionales.
#### Probabilidad: Medio
{Estos archivos||Este archivo} serían identificados rápidamente mediante escaneo automatizado o inspección manual, aunque en este caso específico no se reveló información especialmente sensible.
#### Recomendación
Eliminar {los archivos||el archivo} ".DS_Store" del servidor web. Revisar los procedimientos de control de cambios para garantizar que no se implementen archivos inadecuados en los sistemas de producción. Además, considerar configurar el servidor web para bloquear el acceso a archivos con este nombre.
