---
category: "PWD"
cvss: "9.3"
---
### Password Spraying
El password spraying es una técnica de acceso donde el atacante intenta autenticar contra múltiples cuentas usando un conjunto reducido de contraseñas comunes. A diferencia de la fuerza bruta tradicional, esta técnica evita los bloqueos de cuenta al probar pocas contraseñas por cuenta. Durante la evaluación se encontró que varios usuarios del dominio utilizaban contraseñas comunes o predecibles, lo que permitió comprometer múltiples cuentas mediante esta técnica.

{==Evidencia del ataque: lista de cuentas comprometidas con contraseñas enmascaradas==}
#### Impacto: Alto
Si el password spraying tiene éxito sobre múltiples cuentas, puede derivar en el acceso no autorizado a correos, recursos compartidos, portales internos y servicios críticos. Desde ahí, el atacante puede escalar privilegios, exfiltrar datos, modificar configuraciones y moverse lateralmente, provocando un daño significativo y persistente.
#### Probabilidad: Alto
En entornos donde se emplean contraseñas débiles o reutilizadas y no se cuenta con autenticación multifactor (MFA), la ausencia de mecanismos como bloqueo por intentos fallidos, controles de detección por comportamiento o límites de tasa facilita la explotación de la vulnerabilidad.
#### Recomendación
- Implementar MFA obligatorio en todos los accesos remotos y cuentas con privilegios.
- Forzar políticas de contraseñas seguras: longitud mínima, rechazo de contraseñas comunes o filtradas y rotación periódica.
- Configurar políticas de bloqueo de cuenta tras un número determinado de intentos fallidos.
- Monitorear y alertar sobre patrones de autenticación anómalos.
