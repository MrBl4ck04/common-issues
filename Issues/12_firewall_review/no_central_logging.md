---
category: "LOG"
cvss: "N/A"
---
### Sin Registro Centralizado
El firewall{s below are|| HOSTNAME is} no está configurado con ningún sistema de registro centralizado, como syslog.
#### Impacto: Medio
Aunque los registros se almacenarán en los propios firewalls, solo se conservarán durante un período corto de tiempo. Además, si los firewalls son comprometidos, estos registros podrían ser eliminados por el atacante. Esto podría obstaculizar los procesos de respuesta a incidentes o una investigación forense.
#### Probabilidad: Bajo
La falta de registro centralizado solo representaría un problema si ocurriera un incidente de seguridad que requiriera acceso a la información de los registros.
#### Recomendación
Se recomienda configurar los firewalls para que envíen registros a un servidor syslog remoto utilizando syslog cifrado. Esto puede lograrse con el siguiente comando:

```
logging host <interface> <ip-address> tcp/<port> secure
```

Tenga en cuenta que el host receptor también debe admitir conexiones seguras y que, de forma predeterminada, los ASA detendrán todo el tráfico si el destino TCP de syslog no está disponible. Si no se desea este comportamiento, puede deshabilitarse con el siguiente comando:

```
logging permit-hostdown
```
