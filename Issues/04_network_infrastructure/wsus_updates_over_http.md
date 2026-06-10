---
category: NET
cvss: 6.8
---
### Actualizaciones WSUS Sobre HTTP
{Se observó que varios sistemas estaban||El sistema de muestra estaba} configurado{s||} para obtener actualizaciones mediante el protocolo HTTP. Esta configuración en el {==servidor/estación de trabajo==} de muestra puede verificarse inspeccionando los ajustes configurados en "{==HOSTNAME==}", como se muestra en la captura de pantalla a continuación:

{==SCREENSHOT==}

Esta configuración puede ser abusada por un atacante inyectando actualizaciones maliciosas desde un servidor no autorizado en la red, por ejemplo realizando un ataque de intermediario (man-in-the-middle) mediante envenenamiento ARP o modificando la configuración del proxy en los sistemas vulnerables. Si tiene éxito, el código malicioso se ejecutará bajo privilegios de SYSTEM, lo que derivará en el compromiso total del equipo.

{==OPTION==}Nótese que este ataque no fue ejecutado por Dionach para evitar interrumpir los servidores y la red.
#### Impacto: Alto
Un atacante que explote exitosamente esta mala configuración podría comprometer por completo el sistema afectado. Esto podría resultar en el compromiso total del dominio en caso de que el sistema afectado sea un controlador de dominio.
#### Probabilidad: Medio
Un atacante necesitaría utilizar un servidor WSUS no autorizado en la red, alojándolo localmente y realizando otro ataque como el envenenamiento ARP. Nótese que existen herramientas públicamente disponibles para explotar esto, como Wsuxploit, Wsuspect-proxy y PyWsus.
#### Recomendación
Se recomienda asegurarse de que las actualizaciones WSUS se realicen únicamente sobre HTTPS. Consulte la siguiente documentación de Microsoft para más información:

[https://docs.microsoft.com/en-us/previous-versions/windows/it-pro/windows-server-2012-R2-and-2012/hh852346(v=ws.11)#35-secure-wsus-with-the-secure-sockets-layer-protocol]()
