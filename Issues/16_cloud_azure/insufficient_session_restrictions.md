---
category: "ATH"
cvss: "5.4"
---
### Restricciones de Sesión Insuficientes
El Portal de Azure permite múltiples inicios de sesión simultáneos con las mismas credenciales válidas, asignando una sesión independiente a cada uno.

Además, las sesiones de usuario permanecen válidas después de un largo período de inactividad (más de {==XREF 18==} horas), como se muestra en la siguiente captura de pantalla:

{==XREF_SCREENSHOT==}
#### Impacto: Medio
Si un atacante logra secuestrar la sesión de un usuario, ya sea mediante un ataque de intermediario (MitM) o accediendo a su estación de trabajo, obtendrá acceso a los recursos e información de Azure a los que tiene acceso dicho usuario, y podría tomar el control del entorno de Azure.
#### Probabilidad: Bajo
Un atacante necesitaría secuestrar u obtener acceso de algún otro modo a una sesión válida. El largo tiempo de expiración de sesión ampliaría el período en el que esto podría realizarse.
#### Recomendación
Se recomienda, si es posible, restringir las sesiones simultáneas en el portal y reducir el tiempo de expiración por inactividad. Dado que Microsoft no parece ofrecer actualmente esta funcionalidad, se recomienda abrir un caso de soporte con ellos. Mientras tanto, realizar una evaluación de riesgos para identificar si se pueden implementar otros controles técnicos o de procedimiento para mitigar el problema. De lo contrario, asegurarse de que el personal cierre sesión manualmente en el portal de Azure cuando ya no sea necesaria.
