---
category: "{==APP-CNF/NET==}"
cvss: "6.5"
---
### Base de Datos SQL Permite Conexión Remota
El servicio {==MySQL==} está disponible remotamente en el puerto TCP {==3306==} en los sistemas afectados{||}. Esto expone la versión de la base de datos y del sistema operativo en el banner: "{==BANNER==}".
#### Impacto: Medio
Un atacante puede intentar realizar fuerza bruta a las credenciales de la base de datos para obtener acceso y así {==acceder a las contraseñas de usuarios del CMS o desfigurar el sitio web==}.
#### Probabilidad: Bajo
Un atacante necesitará explotar una contraseña débil de una cuenta de base de datos.
#### Recomendación
Se recomienda filtrar el acceso al puerto TCP {==3306==} desde Internet. Esto es una buena práctica y también es un requisito de los Estándares de Seguridad de Datos PCI.
