---
category: "PRV"
cvss: "N/A"
---
### Sin Políticas de Restricción de Software Aplicadas
Fue posible ejecutar casi cualquier aplicación en la estación{s||} de trabajo de muestra ({==HOSTNAME(s)==}) sin requerir permisos de administrador local. Esto podría permitir que otras configuraciones, como la configuración del proxy de Internet Explorer o la restricción de acceso a la línea de comandos, sean eludidas, o que se intente escalar privilegios locales mediante herramientas de ataque especialmente diseñadas. El siguiente ejemplo muestra que fue posible descargar y ejecutar la herramienta "{==PuTTY==}", diseñada para establecer conexiones remotas a través de varios protocolos de red, incluyendo SSH y Telnet, además de poder actuar como proxy SOCKS:

{==SCREENSHOT==}
#### Impacto: Medio
Un atacante o usuario autenticado podría ejecutar scripts especialmente diseñados para eludir restricciones locales o intentar ataques adicionales de escalada de privilegios.
#### Probabilidad: Medio
Existen numerosas aplicaciones de libre disponibilidad que pueden ejecutarse sin privilegios de administrador y están diseñadas específicamente para eludir restricciones locales.
#### Recomendación
Se recomienda implementar políticas de despliegue y restricción de software para garantizar que todos los {workstations||laptops} cuenten con versiones actualizadas del software aprobado y que el software no aprobado no pueda ser utilizado. Las siguientes guías ofrecen más información sobre la restricción de software en redes Windows:

[https://learn.microsoft.com/en-gb/windows-server/identity/software-restriction-policies/software-restriction-policies]()
[https://learn.microsoft.com/en-gb/windows/security/application-security/application-control/app-control-for-business/applocker/applocker-overview]()
