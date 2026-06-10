---
category: "MOB-DST"
cvss: "3.3"
---
### Aplicación Android Registra Datos Sensibles en los Logs
{== NOTA: Ajustar el impacto y el riesgo según los hallazgos y si es una aplicación UAT o de producción ==}
{==Revisión del código fuente descompilado/Análisis dinámico de la aplicación móvil==} (ver sección {==XREF==}) reveló que la aplicación registra datos sensibles como {==credenciales de inicio de sesión==} en el log del sistema. La siguiente imagen muestra un ejemplo de esto:
{==XREF_Screenshot==}

Como resultado, cualquier otra aplicación en el dispositivo con suficientes privilegios podrá acceder al log del sistema y obtener estos datos.
#### Impacto: Alto
Una aplicación maliciosa que tenga acceso a los logs del sistema podría leer información sensible, como {==credenciales de inicio de sesión==} registradas por la aplicación de {==CLIENTNAME==}. Si se explota, esto podría comprometer la confidencialidad e integridad de los datos de los usuarios.
#### Probabilidad: Bajo
En las versiones más recientes de Android, los logs de las aplicaciones están aislados de otras aplicaciones de terceros. Sin embargo, versiones anteriores de Android (anteriores a la 4.1) permitían el acceso a los logs del sistema por cualquier aplicación de terceros configurada con el permiso READ_LOGS; por lo tanto, si la aplicación de {==CLIENT==} fuera utilizada en una versión más antigua, los datos registrados podrían verse comprometidos.

Además, algunos fabricantes de dispositivos pueden incorporar personalizaciones en el sistema operativo Android que podrían permitir que otras aplicaciones que se ejecutan en el dispositivo lean los logs.
#### Recomendación
Aunque la funcionalidad de registro es útil durante el desarrollo, se recomienda deshabilitar esta funcionalidad, o al menos garantizar que no se registren datos sensibles, una vez finalizado el desarrollo y publicada la aplicación.

{==OPTION: LoggingInProductionApp==} Revisar las directrices actuales de desarrollo seguro de aplicaciones para garantizar que cualquier funcionalidad de depuración o registro sea eliminada de las aplicaciones en producción.
