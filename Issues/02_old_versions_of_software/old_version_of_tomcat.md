---
category: "UPD"
cvss: "TBC"
---
### Versión Desactualizada de Tomcat
El host afectado{s||} {ejecutan||ejecuta} una versión desactualizada ({==VERSION==}) del servidor web Tomcat. La versión estable actual es {==VERSION==}.

La versión específica observada durante la prueba puede ser vulnerable a:

 * {==Ataques de denegación de servicio.==}
 * {==Fuga de información.==}
 * {==Evasión de autenticación.==}

Puede encontrarse información adicional sobre las posibles vulnerabilidades de seguridad asociadas a versiones anteriores de Tomcat en la siguiente URL:

[https://tomcat.apache.org/security.html]()

OPTION: Tenga en cuenta que este número de versión fue obtenido desde una página de error {==(véase la sección XREF),==} por lo que podría ser un falso positivo si el encargado de mantenimiento de la distribución del sistema operativo ha aplicado parches de seguridad retroportados a una versión anterior.
#### Impacto: Medio
Un atacante anónimo podría explotar estas vulnerabilidades para {==obtener acceso a datos sensibles o realizar un ataque de denegación de servicio==} en el servidor{||es}.
#### Probabilidad: Medio
Existen numerosas vulnerabilidades de seguridad documentadas para esta versión y hay varios exploits publicados disponibles; sin embargo, es más probable que causen una denegación de servicio que un compromiso del sistema.
#### Recomendación
Se recomienda verificar la versión del servidor web Tomcat para asegurarse de que está instalada la última versión segura. Puede encontrarse información adicional en el sitio web del proyecto Tomcat:

https://tomcat.apache.org/whichversion.html

Asimismo, se recomienda revisar las políticas y procedimientos para garantizar que el seguimiento de actualizaciones de software sea una responsabilidad asignada, de modo que el sitio web y otros sistemas reciban actualizaciones de seguridad oportunas.
