---
category: "ATH"
cvss: "5.3"
---
### Equipos Windows Permiten Inicio de Sesión SMB mediante Sesión Nula
El sistema{s||} afectado allow{s||} el inicio de sesión anónimo en el recurso compartido "IPC$" a través de SMB.

Esto permite obtener una gran cantidad de información del host Windows, incluyendo:

 * Enumeración de recursos compartidos de red,
 * Extracción de SID,
 * Enumeración de servicios,
 * Lista de exploración del sistema Windows (a través de LANMAN).
#### Impacto: Bajo
Se puede obtener información sobre el dominio por parte de alguien que no tiene credenciales.
#### Probabilidad: Medio
Existen numerosas herramientas que pueden extraer fácilmente esta información.
#### Recomendación
Aunque se trata de un problema relativamente menor, si el acceso limitado por parte de usuarios de inicio de sesión anónimo no es específicamente necesario, debería deshabilitarse. El siguiente artículo de Microsoft ofrece orientación adicional sobre este problema.

[https://support.microsoft.com/en-gb/kb/143474]()
