---
category: "MOB"
cvss: "6.8"
---
### Equipos Portátiles Sin Protección de Cifrado de Disco
El equipo portátil de muestra {==LAPTOP==} proporcionado para pruebas no utilizaba cifrado de disco. Esto permitiría a un atacante con acceso físico al equipo obtener control total y leer o modificar cualquier información almacenada en él.
#### Impacto: Alto
Un atacante que obtenga acceso físico a un equipo portátil, ya sea en las instalaciones o si el equipo fue robado o dado de baja, tendría acceso sin restricciones a la información almacenada en él. Esto podría incluir información sensible, credenciales de inicio de sesión guardadas o contraseñas locales.
#### Probabilidad: Medio
Un atacante necesitaría obtener acceso físico no observado a un equipo portátil. Esto es más probable que ocurra si el equipo es robado, ya sea de la oficina o mientras ha sido llevado fuera de las instalaciones.
#### Recomendación
Se recomienda implementar cifrado de disco completo en todos los equipos portátiles. Existen varias soluciones a nivel empresarial disponibles, como Microsoft BitLocker. Algunos proveedores de sistemas de TI incluyen su propio software de cifrado como parte de un paquete.
