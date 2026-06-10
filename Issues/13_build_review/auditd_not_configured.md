---
category: "LOG"
cvss: "N/A"
---
### Auditd Sin Configurar
El servicio de monitoreo y contabilidad de accesos Auditd está instalado en el servidor{s a continuación||HOSTNAME}; sin embargo, no parece estar configurado. Auditd está integrado estrechamente con el kernel de Linux y proporciona monitoreo y contabilidad de accesos detallados. El servidor{s||} no tiene reglas configuradas en Auditd y, como resultado, solo está en vigor la auditoría predeterminada.
#### Impacto: Medio
La falta de registros de auditoría suficientes podría afectar la capacidad de {==CLIENTNAME==} para identificar actividades sospechosas y podría dificultar las investigaciones posteriores a un incidente.
#### Probabilidad: Bajo
Los sistemas Linux proporcionan un nivel de registro por defecto, aunque no es tan detallado como los registros proporcionados por Auditd. Estos registros típicamente solo serían necesarios en caso de una compromisión del sistema.
#### Recomendación
Se recomienda configurar reglas de Auditd y habilitar el servicio. Consulte el siguiente artículo para obtener más información:

[https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/6/html/security_guide/chap-system_auditing]()
