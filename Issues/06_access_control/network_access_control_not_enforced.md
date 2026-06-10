---
category: "NET"
cvss: "4"
---
### Control de Acceso de Red No Implementado
Fue posible conectar cualquier dispositivo de red a la red interna y comenzar a acceder a los servicios de red, siempre que hubiera disponible un puerto de red activo y con parches aplicados. Esto indica que no se aplica ningún control de acceso centralizado en la red en sí misma, aunque el control de acceso a recursos específicos se aplica mediante el uso de autenticación y autorización local o del dominio de Active Directory.
#### Impacto: Medio
Un usuario interno podría conectar su propio portátil o dispositivo de red a la red interna con el fin de recopilar información, eludir políticas de restricción o intentar comprometer la red interna.
#### Probabilidad: Bajo
La distribución de la oficina y el patrón de trabajo de {==CLIENTNAME==} hace probable que un intento de conectar dispositivos de red locales pasara desapercibido. Explotar este problema para acceder a recursos internos requeriría el uso de credenciales válidas, o bien que un atacante explotara otras vulnerabilidades en la red, lo que podría disuadir a los usuarios internos.
#### Recomendación
Se recomienda implementar control de acceso de red. Existen varios mecanismos potenciales para lograrlo, incluyendo cuarentena de antivirus, filtrado de acceso remoto y escaneo de parches. Los siguientes artículos muestran ejemplos de posibles soluciones:

Microsoft Network Access Protection
[https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-server-2012-R2-and-2012/hh831683(v=ws.11)]()

Cisco Network Admission Control
[https://www.cisco.com/c/en/us/products/collateral/security/nac-appliance-clean-access/product_data_sheet0900aecd802da1b5.html]()
