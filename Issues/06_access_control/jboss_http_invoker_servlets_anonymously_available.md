---
category: "APP-CNF"
cvss: "10.0"
---
### Servlets HTTP Invoker de JBoss Disponibles Anónimamente
Los servlets HTTP Invoker de JBoss están habilitados y disponibles de forma anónima en {el||los} servidor{||es} JBoss en {la siguiente URL||las siguientes URLs}:

{==URL/invoker/EJBInvokerServlet==}

El servlet EJBInvoker puede utilizarse para desplegar aplicaciones web arbitrarias en un servidor JBoss mediante el envío de una solicitud POST especialmente diseñada a la página "/invoker/EJBInvokerServlet". Un atacante no autenticado podría explotar esto para cargar una aplicación web con shell de comandos en los servidores JBoss afectados, permitiendo la ejecución de comandos arbitrarios en el servidor anfitrión dentro del contexto del usuario del servicio JBoss.

{==OPTION==} Cabe señalar que, durante las pruebas, los servidores JBoss muestreados fueron identificados como ejecutándose con privilegios a nivel SYSTEM, tal como se discute en la sección {==XREFOverPrivilegedServices==}.

{==OPTION==} Durante las pruebas, este problema fue explotado para desplegar una aplicación web con shell de comandos en el servidor JBoss en la URL. Una vez desplegado, fue posible ejecutar comandos del sistema para {==add a local administrator user to the systems in order to further compromise network resources==}, como se muestra en los siguientes ejemplos:

{==URL==}/cmd/cmd.jsp?cmd=whoami

```
{==nt authority\system==}
```

{==OPTION==} Utilizando las cuentas de administrador local creadas, fue posible emplear ataques de escalada de privilegios para comprometer completamente el dominio de Active Directory.

Información adicional sobre esta vulnerabilidad está disponible en la siguiente URL:

[https://www.imperva.com/blog/archive/threat-advisory-a-jboss-as-exploit-web-shell-code-injection/]()
#### Impacto: Alto
Un atacante puede desplegar aplicaciones web arbitrarias en los servidores afectados y ejecutar código arbitrario dentro del contexto del usuario del servicio JBoss. Esto podría resultar en el compromiso total de los servidores anfitriones y en ataques adicionales contra los recursos de red.
#### Probabilidad: Alto
Este problema puede ser explotado por un atacante no autenticado. Existe código de explotación público disponible libremente y esta es una vulnerabilidad ampliamente conocida y comúnmente explotada.
#### Recomendación
Si los HTTP invokers no son necesarios, deben deshabilitarse como parte de los procedimientos de hardening del servidor. Información adicional sobre cómo deshabilitar los HTTP invokers, así como pautas generales de hardening de JBoss, está disponible en la siguiente URL:

[https://developer.jboss.org/docs/DOC-12188]()

Si los HTTP invokers son específicamente necesarios, asegurarse de que estén protegidos tanto requiriendo autenticación como estando disponibles únicamente desde el host local. {==OPTION REDHAT==} Información adicional sobre cómo asegurar los HTTP invokers está disponible en la siguiente URL:

{==OPTION RHEL5==} [https://access.redhat.com/documentation/en-us/jboss_enterprise_application_platform_common_criteria_certification/5/html/administration_console_quick_start_guide/ch04s02]()

{==OPTION==} Adicionalmente, considerar ejecutar los servicios JBoss bajo una cuenta con menores privilegios. Generalmente, las aplicaciones no requieren permisos a nivel SYSTEM y el "Network Service" integrado u otra cuenta local o de dominio con bajos privilegios será suficiente.
