---
category: "CNF"
cvss: "N/A"
---
### Sincronización de Tiempo Sin Configurar
El firewall{s a continuación no tienen|| HOSTNAME no tiene} configurada ninguna forma de sincronización de tiempo, como NTP. La sincronización de tiempo en los dispositivos de red es importante ya que varios protocolos de autenticación dependen de una hora del sistema precisa, pero más importante aún para garantizar que los registros de eventos generados por el dispositivo tengan marcas de tiempo precisas que permitan correlacionarlos con otros sistemas.
#### Impacto: Medio
La falta de sincronización de tiempo dificultaría la correlación de eventos en los registros. Esto podría complicar una investigación forense y obstaculizar la resolución de incidentes. Además, la falta de sincronización de tiempo podría interrumpir sistemas que dependen de una hora precisa, como algunos sistemas de autenticación.
#### Probabilidad: Bajo
Con el tiempo, la configuración inicial podría derivar gradualmente, resultando en que el dispositivo quede configurado con la hora incorrecta.
#### Recomendación
Se recomienda configurar el dispositivo para obtener actualizaciones de tiempo de al menos un servidor NTP de confianza, preferiblemente más, como tres o cinco, para que el software pueda ignorar automáticamente las fuentes con hora incorrecta. Además, considerar habilitar la autenticación para el servicio NTP. NTP puede configurarse mediante el siguiente comando:

```
ntp server <server IP> source outside
```
