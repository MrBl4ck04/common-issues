---
category: "ACC"
cvss: "8.0"
---
### Usuario de Dominio con Privilegios de Administrador Local
La cuenta de dominio provista para la evaluación cuenta con privilegios de administración local sobre el equipo asignado. Considerando que esta cuenta de dominio es de bajos privilegios, presenta un riesgo sobre la seguridad interna ya que estos usuarios de dominio tienen control administrativo sobre sus equipos respectivos.

{==Evidencia de privilegios de administrador local en el equipo asignado==}
#### Impacto: Alto
Un atacante con acceso a una cuenta de dominio puede tener privilegios administrativos sobre el equipo asignado a dicha cuenta, permitiendo la extracción de contraseñas de memoria, ficheros SAM y SYSTEM y, posteriormente, obtener los hashes de usuarios locales. Esto también permite modificar parámetros internos del equipo, crear usuarios locales y establecer persistencia dentro de la organización.
#### Probabilidad: Medio
Aunque las cuentas privilegiadas siguen protegidas por contraseñas, existe un riesgo real de que sean comprometidas si no se aplican políticas fuertes de seguridad (contraseñas robustas, autenticación multifactor, etc.), especialmente si los usuarios no siguen buenas prácticas.
#### Recomendación
Restringir los privilegios de los usuarios de dominio sobre sus equipos asignados. Implementar el principio de mínimo privilegio, asegurando que los usuarios de dominio estándar no tengan derechos de administrador local en sus estaciones de trabajo. Considerar el uso de Microsoft LAPS (Local Administrator Password Solution) para gestionar las contraseñas de administrador local de forma centralizada y segura.
