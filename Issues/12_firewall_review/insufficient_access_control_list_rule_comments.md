---
category: "PRC"
cvss: "N/A"
---
### Comentarios Insuficientes en las Reglas de Listas de Control de Acceso
{== OPTION Object descriptions and filter rules comments in the configuration files for the reviewed firewalls revealed that a large number of entries did not have any comments.==}
{== OPTION Object descriptions and filter rules comments in the configuration files for the reviewed firewalls revealed that a number of firewall rules exist with insufficient comments, in the sense that these do not explain the purpose of the rule.==}
#### Impacto: Bajo
Sin comentarios claros, el personal técnico podría tener dificultades para comprender ciertas reglas, configuraciones y ajustes, especialmente si son nuevos en la organización. Esto también podría dificultar determinar si las reglas del firewall siguen siendo necesarias. Además, con el paso del tiempo, no quedará claro para qué sirven las reglas ni si siguen siendo requeridas, lo que hace la configuración más propensa a errores.
#### Probabilidad: Medio
{==Several|A large number of==} reglas sin comentarios fueron identificadas. Es probable que un miembro del personal que encuentre dificultades al leer el archivo de configuración busque asesoramiento de un colega, aunque esto puede no siempre ser posible; por ejemplo, si los miembros del personal que crearon las reglas ya no trabajan en la organización.
#### Recomendación
Se recomienda agregar una descripción clara a cada regla que incluya el responsable, la fecha y el propósito de la regla, o una referencia de ticket que ayude al personal al revisar el archivo de configuración. Para más información, consulte el siguiente enlace:

[https://www.dionach.com/blog/cisco-asa-firewall-hardening/#add_comments]()
