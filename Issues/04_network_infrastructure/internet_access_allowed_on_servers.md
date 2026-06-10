---
category: "CNF"
cvss: "N/A"
---
### Acceso a Internet Permitido en Servidores
Una revisión de los servidores en alcance reveló que el acceso a Internet saliente estaba permitido, como se muestra en la siguiente prueba de concepto:

{==SCREENSHOT==}
#### Impacto: Alto
Un atacante que haya comprometido un servidor puede mantener acceso persistente e intentar comprometer otros sistemas internos descargando scripts y herramientas maliciosas. Además, el servidor podría ser comprometido por malware mediante descargas no autorizadas al navegar por la web.
#### Probabilidad: Bajo
Un atacante primero necesitaría comprometer un servidor, o un administrador necesitaría visitar un sitio web malicioso.
#### Recomendación
A menos que el acceso a Internet sea específicamente necesario, por ejemplo en servidores WSUS para descargar parches de Microsoft, debe ser deshabilitado o restringido a destinos y servicios específicos.
