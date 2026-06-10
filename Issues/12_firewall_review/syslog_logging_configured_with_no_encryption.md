---
category: "CRY"
cvss: "3.5"
---
### Registro Syslog Configurado Sin Cifrado
El firewall{s a continuación no están|| HOSTNAME no está} configurado para cifrar el tráfico syslog enviado a sistemas remotos.
#### Impacto: Medio
Un atacante podría obtener información de registro potencialmente sensible relacionada con la red y los firewalls. Esto podría resultar en la exposición de datos relevantes para futuros ataques dirigidos.
#### Probabilidad: Bajo
Un atacante necesitaría obtener acceso a la red interna para interceptar la comunicación syslog.
#### Recomendación
Se recomienda cifrar el tráfico syslog. Esto puede lograrse mediante el siguiente comando:

```
logging host <interface> <ip-address> tcp/<port> secure
```

Tenga en cuenta que el host receptor también debe admitir conexiones seguras y que, por defecto, los ASA detendrán todo el tráfico si el destino syslog TCP no está disponible. Si no se desea este comportamiento, puede deshabilitarse con el siguiente comando:

```
logging permit-hostdown
```
