---
category: "PWD"
cvss: "TBC"
---
### Contraseñas Débiles de Base de Datos Oracle
La base de datos Oracle ejecutándose en el sistema{s||} afectado{s||} {tiene||tienen} varios usuarios con contraseñas muy {==débiles y/o predeterminadas==}. Estos se listan a continuación. Tenga en cuenta que las contraseñas están enmascaradas.

{==TABLE==}
#### Impacto: Alto
Un atacante que adivine la contraseña de una cuenta de usuario válida podría acceder a cualquier dato en la instancia de Oracle al que esa cuenta tenga acceso. Esto podría resultar en la ejecución de comandos del sistema operativo si el usuario tiene privilegios suficientes.
#### Probabilidad: Alto
Muchas de estas contraseñas serían adivinadas rápidamente, especialmente por alguien con conocimiento de los procedimientos internos de {==CLIENTNAME==}. {==OPTION==} Muchas de estas contraseñas son contraseñas predeterminadas ampliamente conocidas y serían adivinadas rápidamente por un atacante.
#### Recomendación
Se recomienda asegurarse de que las cuentas estén protegidas con contraseñas complejas y robustas que no estén basadas en el nombre de usuario, frases comunes, datos organizacionales, ni secuencias alfanuméricas conocidas, y que tengan al menos 8 caracteres y contengan mayúsculas, minúsculas y caracteres especiales. Deshabilite los usuarios que no sean necesarios.
