---
category: "PWD"
cvss: "9.1"
---
### Políticas de Bloqueo de Cuenta No Aplicadas en el Dominio
La política de dominio no establece un límite de intentos fallidos de inicio de sesión (Lockout Threshold), lo que significa que las cuentas de usuario nunca se bloquean tras múltiples intentos incorrectos. Esta configuración permite que un atacante pueda realizar intentos ilimitados de adivinación de contraseñas sobre cuentas de dominio sin ser impedido, aumentando el riesgo de compromiso de credenciales.

{==Evidencia de la configuración de política de bloqueo vacía o con valor 0==}
#### Impacto: Alto
La ausencia de bloqueo automático de cuentas incrementa la probabilidad de ataques de fuerza bruta o adivinación de contraseñas. Si un atacante logra obtener credenciales válidas, podría acceder a información sensible, escalar privilegios y comprometer otros sistemas dentro del dominio, afectando la seguridad general de la red.
#### Probabilidad: Medio
Dado que las cuentas de dominio nunca se bloquean tras intentos fallidos, un atacante podría probar contraseñas de manera ilimitada. Esto aumenta la posibilidad de que se comprometan cuentas, especialmente si los usuarios no utilizan contraseñas fuertes.
#### Recomendación
Se recomienda configurar un umbral de bloqueo de cuentas adecuado en la política de dominio (por ejemplo, 3 a 5 intentos fallidos) y definir un tiempo de bloqueo temporal o requerir intervención administrativa para desbloquearlas. Además, se debe monitorear los intentos de inicio de sesión fallidos y generar alertas ante patrones sospechosos, asegurando que las cuentas utilicen contraseñas robustas y, cuando sea posible, implementando autenticación multifactor (MFA) para aumentar la seguridad de las cuentas de dominio.
