---
category: "PRV"
cvss: "N/A"
---
### Cuentas de Prueba Potencialmente Innecesarias en Active Directory
Las siguientes cuentas en el dominio {==DOMAIN==} parecen haber sido utilizadas con fines de prueba.

{==LIST==}
#### Impacto: Bajo
Un atacante que comprometa una cuenta de prueba podría establecer un punto de apoyo dentro del dominio {==DOMAIN==}. Esto podría resultar en que dicho acceso sea utilizado para lanzar ataques adicionales que solo son posibles con una cuenta de dominio.
#### Probabilidad: Medio
Las cuentas de prueba son un objetivo frecuente para los atacantes, ya que suelen tener privilegios excesivos y contraseñas débiles. Sin embargo, un atacante necesitaría explotar otra vulnerabilidad, como el uso de contraseñas débiles, para aprovechar este problema.
#### Recomendación
Se recomienda asegurarse de que cuando se creen cuentas de prueba, solo se les otorguen los permisos relevantes para su propósito, tengan una contraseña fuerte y única, estén configuradas para expirar tras un período de tiempo corto, y sean deshabilitadas o eliminadas manualmente cuando ya no sean necesarias.
