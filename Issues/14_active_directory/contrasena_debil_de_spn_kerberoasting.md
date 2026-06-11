---
category: "AD"
cvss: "7.9"
---
### Contraseña Débil de SPN (Kerberoasting)
Los nombres principales de servicio (Service Principal Names, SPN) son una forma en que Microsoft identifica dónde se ejecutan los servicios en un dominio Active Directory. Estos SPN se adjuntan a cuentas dentro del directorio activo y cualquier usuario de dominio tiene la capacidad de buscar estos atributos y solicitar acceso al servicio que brindan. El controlador de dominio emite un ticket de Kerberos al usuario solicitante; este ticket incluye la contraseña cifrada y el hash para el usuario bajo el cual se ejecuta el servicio.

Se identificaron cuentas SPN en el dominio cuyas contraseñas son débiles, lo que las hace susceptibles a ser descifradas mediante ataques offline (Kerberoasting).

{==Lista de cuentas SPN con contraseñas débiles identificadas==}
#### Impacto: Alto
Un atacante podría solicitar tickets Kerberos para todos los SPN listados en el dominio e intentar descifrar las contraseñas mediante fuerza bruta offline. Si los servicios SPN se ejecutan bajo un contexto de usuario de dominio, el atacante podría comprometer esa cuenta y utilizar sus permisos para acceder a recursos críticos, escalar privilegios o comprometer el dominio completo.
#### Probabilidad: Medio
Aunque las cuentas asociadas a SPN están protegidas por contraseñas, existe la posibilidad de que sean comprometidas si no se aplican políticas de seguridad robustas, como contraseñas largas y complejas. El ataque Kerberoasting es bien conocido y existen herramientas públicas que lo automatizan.
#### Recomendación
- Implementar el uso de cuentas de servicio administradas (Managed Service Accounts, MSA o gMSA) siempre que sea posible, ya que gestionan automáticamente el cambio periódico de contraseñas con contraseñas muy complejas y largas.
- Asegurar que todas las cuentas de servicio, incluidas las MSA, utilicen contraseñas robustas de al menos 25 caracteres, combinando letras mayúsculas, minúsculas, números y caracteres especiales.
- Realizar auditorías periódicas de los SPN definidos en el dominio para identificar y remediar cuentas con contraseñas débiles.
- Monitorear solicitudes de tickets Kerberos (TGS) anómalas como indicador de posibles ataques Kerberoasting.
