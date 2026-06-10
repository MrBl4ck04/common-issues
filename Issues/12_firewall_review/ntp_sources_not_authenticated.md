---
category: "TBA"
cvss: "TBA"
---
### Fuentes NTP Sin Autenticación
Una revisión de las configuraciones del firewall reveló que la autenticación NTP estaba deshabilitada en los dispositivos. La sincronización de tiempo para los dispositivos de red es inherentemente importante, no solo para los distintos servicios que hacen uso del tiempo, sino también para el registro preciso de eventos. Las direcciones IP de los servidores NTP para {==each/the==} firewall se indican a continuación:

{==Bullet list per firewall==}
#### Impacto: Medio
Un atacante que logre modificar la hora de un dispositivo con una actualización de tiempo incorrecta dificultaría la correlación de los registros del sistema durante un análisis forense. Esto podría resultar en la interrupción de servicios que dependen de una hora precisa, como algunos servicios de autenticación, generando potencialmente una denegación de servicio.
#### Probabilidad: Bajo
Sin autenticación NTP configurada, un atacante podría intentar actualizar la hora enviando actualizaciones de tiempo maliciosas. Un atacante podría hacer esto utilizando herramientas disponibles o enviando paquetes de red personalizados y suplantando la dirección de origen.
#### Recomendación
Se recomienda configurar la autenticación de tiempo NTP. {==OPTION If Cisco==} Esto puede lograrse mediante los siguientes comandos:

```
ntp authenticate
ntp trusted-key <key-id>
ntp authentication-key <key-id> md5 <key-string>
ntp server <ip-address> key <key-id>
```

Como mínimo, asegúrese de configurar múltiples fuentes de tiempo independientes y confiables, como tres o más, de modo que el software NTP ignore automáticamente las fuentes con hora incorrecta.
