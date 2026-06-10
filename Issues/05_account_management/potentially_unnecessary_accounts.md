---
category: "PRV"
cvss: "N/A"
---
### Cuentas Potencialmente Innecesarias
Una revisión de la membresía de Active Directory para el dominio {==DOMAIN==} identificó que aproximadamente el {==PERCENTAGE==}% de las cuentas activas no habían sido accedidas en más de 90 días, y aproximadamente el {==PERCENTAGE==}% no habían sido accedidas en más de 1 año.

Tenga en cuenta que esta información se basa en los metadatos de cuentas de usuario almacenados por un controlador de dominio, por lo que podría ser un falso positivo, ya que estos metadatos no siempre se replican correctamente entre controladores de dominio.
#### Impacto: Medio
Las cuentas que no han sido utilizadas durante algún tiempo pueden indicar personal o contratistas que se han ido, pero que aún pueden conocer la contraseña y, en algunos casos, todavía tener la capacidad de iniciar sesión de forma remota. Adicionalmente, las cuentas sin uso son menos propensas a estar sujetas a las mismas restricciones de contraseña que otras cuentas, y también tienen mayor probabilidad de tener configuraciones de permisos inadecuadas. Esto podría resultar en un acceso no autorizado a sistemas internos.
#### Probabilidad: Bajo
Las cuentas necesitarían tener contraseñas débiles para que este problema sea explotado. Para que la cuenta sea accedida por el usuario que debería haberla tenido deshabilitada, probablemente necesitarán acceso remoto.
#### Recomendación
Se recomienda eliminar o deshabilitar las cuentas que no sean necesarias. Revise los procedimientos actuales de altas, bajas y modificaciones de personal para asegurarse de que TI sea informado sobre cualquier cuenta innecesaria, y que TI revise regularmente el Active Directory en busca de cuentas inactivas.
