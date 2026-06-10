---
category: "CNF"
cvss: "4.4"
---
### Tiempo de Espera de Sesión Insuficiente en la Interfaz Administrativa
Los siguientes dispositivos tienen configurado un tiempo de espera de sesión potencialmente insuficiente en sus interfaces administrativas.

{==Table listing device, interface (protocol), timeout for each==}
#### Impacto: Medio
Si alguien secuestrara una sesión inactiva, o recuperara el acceso a una sesión cerrada de forma indebida, podría intentar continuar introduciendo comandos y modificando la configuración del dispositivo en el contexto de la conexión original.
#### Probabilidad: Bajo
Un atacante necesitaría secuestrar una sesión existente que haya sido abandonada, u obtener acceso al equipo de un administrador.
#### Recomendación
Se recomienda establecer un tiempo de espera en un valor apropiado, como 10 minutos.

{==OPTION if Cisco==}
```
console timeout <timeout-minutes>
http server idle-timeout <timeout-minutes>
ssh timeout <timeout-minutes>
```
