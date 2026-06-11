---
category: "PWD"
cvss: "8.0"
---
### Política de Contraseñas Débil
Realizando un análisis de la complejidad de las contraseñas a partir de los hashes obtenidos, se logró crackear {==X de X==} hashes correspondientes a cuentas habilitadas, obteniendo acceso a las cuentas afectadas. Las contraseñas de las cuentas comprometidas presentan baja complejidad y reutilización, siendo susceptibles a ser crackeadas o adivinadas.

{==Tabla o lista de usuarios y contraseñas comprometidas con valores enmascarados==}
#### Impacto: Alto
La obtención de las contraseñas de las cuentas comprometidas permite a un atacante potencial acceder a recursos internos con privilegios de usuario legítimo. Esto podría derivar en exfiltración de información, modificación de datos, ejecución de acciones maliciosas o incluso movimientos laterales hacia sistemas más críticos dentro de la red.
#### Probabilidad: Alto
Las contraseñas de las cuentas comprometidas presentan baja complejidad y reutilización, por lo que son susceptibles a ser crackeadas mediante ataques de diccionario u offline.
#### Recomendación
Se recomienda implementar una política de contraseñas robusta que incluya:

- Longitud mínima de 12 caracteres.
- Uso obligatorio de mayúsculas, minúsculas, números y caracteres especiales.
- Rotación periódica de contraseñas.
- Prohibición de reutilización de credenciales anteriores.

En el caso de cuentas administradoras, las contraseñas deben ser aún más robustas, de al menos 16 caracteres de longitud, con una renovación mínima cada 3 meses.
