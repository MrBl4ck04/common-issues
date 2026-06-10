---
category: "TBC"
cvss: "TBC"
---
### Dispositivos de Red con Credenciales por Defecto
El siguiente servicio{s||} {were||was} observado utilizando credenciales por defecto{==, including a default lack of authentication,==} en {their||its} {==OPTION web interface{s||}==}. Tenga en cuenta que, debido a la gran cantidad de servicios, se utilizó un enfoque de muestreo y podrían existir servicios adicionales con contraseñas por defecto que no fueron reportados.

{==SERVICES==}

Esto puede observarse en el siguiente ejemplo, para el {==OPTION switch==} en {==HOST==} que utilizaba las credenciales por defecto "{==USER/PASSWORD==}":

{==SCREENSHOT==}
#### Impacto: Bajo
{==OPTION Adjust for interesting devices==}Un atacante con acceso a {these||this} sistema{s||} podría acceder a información no autorizada y potencialmente dejar el dispositivo{s||} fuera de servicio. Sin embargo, los dispositivos identificados fueron predominantemente impresoras y otros dispositivos de explotabilidad limitada.
#### Probabilidad: Medio
Aunque este problema sería identificado rápidamente mediante inspección manual, un atacante tendría que estar motivado para atacar a la organización de esta manera. Sin embargo, cualquier usuario no autenticado con acceso a nivel de red podría explotar esta vulnerabilidad.
#### Recomendación
Se recomienda cambiar la contraseña por defecto{s||} de los sistema{s||} identificados. Consulte las siguientes pautas sobre cómo implementar contraseñas seguras:

[https://www.ncsc.gov.uk/collection/passwords/updating-your-approach]()

Revisar las políticas y procedimientos para asegurarse de que el software y los sistemas tengan su contraseña por defecto cambiada antes de su despliegue.
