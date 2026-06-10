---
category: "CRY"
cvss: "6.1"
---
### Estaciones de Trabajo Sin Cifrado de Disco
La estación{s||} de trabajo de muestra proporcionada a Dionach no utilizaba cifrado de disco. Esto permitiría a un atacante con acceso físico a una estación de trabajo obtener control total y leer o modificar cualquier información en la estación{s||} de trabajo. {==EITHER==} La discusión con el personal de TI indicó que el cifrado no se utiliza típicamente en estaciones de trabajo o laptops. {==OR==} La discusión con el personal de TI indicó que el cifrado generalmente solo se implementa en sistemas particularmente sensibles, como las laptops.
#### Impacto: Alto
Un atacante que obtenga acceso físico a una estación de trabajo, ya sea en las instalaciones de {==CLIENTNAME==}, o si el equipo fue robado o dado de baja, tendría acceso sin restricciones a la información almacenada en él. Esto podría incluir información sensible, credenciales de inicio de sesión guardadas o contraseñas locales.
#### Probabilidad: Bajo
Un atacante necesitaría obtener acceso físico desapercibido a una estación de trabajo. Esto es más probable que lo realice alguien que tenga acceso autorizado al sistema interno.
#### Recomendación
Se recomienda implementar cifrado completo del disco en todas las estaciones de trabajo de la red de {==CLIENTNAME==}. Existen diversas soluciones a nivel empresarial disponibles, como Microsoft BitLocker. Algunos proveedores de sistemas de TI incluyen su propio software de cifrado como parte de un paquete.
