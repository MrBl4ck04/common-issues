---
category: "CNF"
cvss: "4.6"
---
### Usuarios de Dominio con Permiso para Unir Equipos al Dominio
Durante las pruebas, fue posible unir la estación de trabajo {==NAME==} al dominio {==DOMAIN==} utilizando el usuario de prueba con bajos privilegios {==ACCOUNT==}, como se muestra a continuación:

{==SCREENSHOT==}

Como resultado, un atacante con acceso a una cuenta de dominio con bajos privilegios puede conectar su equipo a la red {==DOMAI==} y unirlo al dominio.
#### Impacto: Medio
Cualquier usuario puede conectar un sistema a la red de {==CLIENTNAME==} y unirlo al dominio {==DOMAIN==}. Esto podría ser explotado para conectar un sistema, como un equipo personal, al dominio. Un atacante tendría derechos de administrador local en dicho sistema, lo que podría ser utilizado para facilitar ataques adicionales contra los recursos de la red.
#### Probabilidad: Medio
Este es el comportamiento predeterminado de Active Directory; sin embargo, un atacante necesitaría una cuenta de dominio para explotar este problema.
#### Recomendación
Se recomienda revisar los usuarios y grupos con permiso para unir sistemas al dominio, a fin de garantizar que dichos privilegios sean apropiados. El siguiente artículo de TechNet proporciona orientación adicional para restringir esta política:

[https://learn.microsoft.com/en-us/archive/technet-wiki/5446.active-directory-how-to-prevent-authenticated-users-from-joining-workstations-to-a-domain]()
