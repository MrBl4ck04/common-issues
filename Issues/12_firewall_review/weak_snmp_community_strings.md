---
category: "TBA"
cvss: "TBA"
---
### Cadenas de Comunidad SNMP Débiles
Los dispositivos de red a continuación utilizan SNMP con cadenas de comunidad débiles, lo que permite a un atacante leer y potencialmente modificar información de configuración en los dispositivos.

{==List devices, snmp version, access type (read/write), and MASKED community strings==}
#### Impacto: Medio
Un atacante con acceso de lectura al servicio SNMP podría enumerar una gran cantidad de información sobre el dispositivo, su configuración, detalles de red y más. Esta información podría ser utilizada posteriormente como parte de un ataque dirigido.
{==OPTION write access==} Un atacante con acceso de escritura al servicio SNMP podría recuperar y modificar la configuración completa del dispositivo. Esto podría permitirle obtener control total del dispositivo y del tráfico que se permite a través de él.
#### Probabilidad: Medio
Las cadenas de comunidad débiles aumentan la probabilidad de un ataque exitoso basado en diccionario o fuerza bruta. Existen varias herramientas disponibles que un atacante podría utilizar para esto, sin necesidad de habilidades avanzadas.
#### Recomendación
Si el acceso SNMP no es necesario, debe deshabilitarse. Si SNMP es requerido, se recomienda actualizar el servicio para utilizar únicamente la versión 3 y asegurarse de que la autenticación y el cifrado estén habilitados. Si el dispositivo no admite la versión 3 o como solución temporal a corto plazo, asegúrese de que la cadena de comunidad sea cambiada a un valor único y difícil de adivinar. {==OPTION if Cisco==} Para obtener más información sobre cómo configurar esto en Cisco ASA, consulte el siguiente enlace:

[https://www.dionach.com/blog/cisco-asa-firewall-hardening/#use_non_default_community]()
