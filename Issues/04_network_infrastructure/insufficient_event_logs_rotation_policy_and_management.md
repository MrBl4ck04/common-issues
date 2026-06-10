---
category: "TBC"
cvss: "TBC"
---
### Política de Rotación y Gestión de Registros de Eventos Insuficiente
Se encontró que los sistemas {==dentro del dominio==} solo retienen registros de auditoría localmente por un período corto de tiempo. Por ejemplo, se observó que el controlador de dominio {==DCNAME==} tenía almacenados aproximadamente {==NUMBER==} días de registros de seguridad, como se muestra a continuación:

{==SCREENSHOT==}
#### Impacto: Medio
Los eventos registrados por los controladores de dominio y otros servidores pueden no estar disponibles cuando se requieran para una investigación. Como resultado, se podría perder información crítica para el análisis post-incidente.
#### Probabilidad: Medio
Los sistemas Windows generan por defecto una gran cantidad de información de registro de eventos y rápidamente alcanzan el tamaño máximo de registro predeterminado.
#### Recomendación
Se recomienda revisar las configuraciones de registro de eventos en los controladores de dominio y en cualquier otro sistema en producción. En la medida de lo posible, se debe centralizar la recopilación de registros con una política de retención adecuada. Se debe determinar qué eventos registrar, como éxitos y fallos de inicio de sesión, las métricas adecuadas para evaluar dichos eventos, y un calendario de revisión de registros apropiado. Puede encontrarse más información sobre cómo configurar la política de retención en la siguiente URL:

[https://docs.microsoft.com/en-us/troubleshoot/windows-server/group-policy/set-event-log-security-locally-or-via-group-policy]()

Aunque el tiempo de retención de registros debe depender del tipo y la criticidad de los registros, así como de la política de Group Policy en uso, se recomienda conservar los registros durante al menos 90 días.
