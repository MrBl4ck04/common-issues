---
category: "UPD"
cvss: "TBC"
---
### Envenenamiento Remoto del Listener Oracle TNS
El listener Oracle TNS remoto disponible en el sistema afectado{s||} en el puerto TCP {==1521==} {es||son} vulnerable a ataques de envenenamiento remoto. Esto permite a un atacante registrar un servicio falso con el listener, engañándolo para que desvíe las conexiones de los clientes hacia un servidor bajo el control del atacante. Esto podría permitir a un atacante realizar ataques de man-in-the-middle, secuestro de sesiones o denegación de servicio (p. ej., CVE-2012-1675).

Tenga en cuenta que el listener Oracle TNS parece estar ejecutando la versión {==XREF_VERSION==}.

{==OPTION==} No se intentó explotar esta vulnerabilidad, ya que redireccionaría a los usuarios legítimos que utilizan este servicio, provocando una denegación de servicio.
#### Impacto: Medio
Un atacante que explote esta vulnerabilidad podría interceptar las credenciales de los usuarios y otros datos sensibles enviados hacia o desde el servidor, secuestrar las sesiones de los usuarios para ejecutar comandos en el servidor, o dejar el servidor inaccesible para los usuarios legítimos.
#### Probabilidad: Medio
La vulnerabilidad está bien documentada y existen pruebas de concepto disponibles públicamente. Sin embargo, la explotación probablemente resulte en una denegación de servicio.
#### Recomendación
Se recomienda actualizar Oracle a la última versión segura y compatible. Puede encontrarse información adicional en la siguiente URL:

[http://www.oracle.com/technetwork/indexes/downloads/index.html]()

Asimismo, se recomienda revisar las políticas y procedimientos actuales de actualización y parcheo de software para garantizar que los sistemas sean parcheados de manera oportuna a fin de defenderse contra las amenazas emergentes.
