---
category: "CRY"
cvss: "2.4"
---
### BitLocker Solo Cifra el Espacio Utilizado
El equipo{s portátil usan|| portátil usa} BitLocker para el cifrado de disco; sin embargo, BitLocker ha sido configurado para cifrar únicamente el espacio utilizado en la unidad, en lugar de cifrar el disco completo.
#### Impacto: Medio
La información que se almacenó previamente en la unidad antes de instalar Windows podría seguir presente en las áreas sin uso del disco. Esto podría incluir información personal potencialmente sensible, configuración del sistema o hashes de contraseñas.
#### Probabilidad: Bajo
Conversaciones con el personal de {==CLIENTNAME==} indicaron que los equipos portátiles nunca tendrían datos sensibles almacenados antes de ser cifrados, ya que los equipos recién adquiridos solo tendrían la imagen de fábrica, sobre la cual se instalaría la imagen de Windows. Sin embargo, existe la posibilidad de que datos queden expuestos si la imagen de Windows se implementa en sistemas más antiguos que hayan sido utilizados previamente sin cifrado.
#### Recomendación
Se recomienda configurar BitLocker para cifrar el disco completo, en lugar de solo el espacio utilizado. Esto puede hacerse estableciendo el tipo de cifrado en "Cifrado completo" en la Group Policy, como se describe en el artículo a continuación. Tenga en cuenta que esta política solo afectará a los sistemas cifrados después de que se defina la política. Los sistemas existentes deben ser descifrados y vueltos a cifrar para cifrar los discos completamente.

[https://docs.microsoft.com/en-us/windows/security/information-protection/bitlocker/bitlocker-group-policy-settings#bkmk-detypefdd]()
