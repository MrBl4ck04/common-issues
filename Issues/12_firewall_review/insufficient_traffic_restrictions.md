---
category: "TBA"
cvss: "TBA"
---
### Restricciones de Tráfico Insuficientes
Una revisión de las reglas del firewall en los dispositivos analizados mostró que, aunque la mayoría de las reglas están vinculadas a un origen y destino específicos y tienen servicios definidos, un gran número de reglas no cuenta con restricciones de tráfico suficientes. Los dispositivos a continuación tenían reglas de firewall potencialmente sin restricciones. Consulte {==XREF Appendix D==} para obtener una lista de las reglas potencialmente permisivas identificadas.

{==List devices; If all rules can fit in less than 5 pages consider adding them directly to this issue rather than an appendix. If in appendix consider summarising the nature of the violating rules here==}
#### Impacto: Alto
El impacto de tener reglas de firewall sin restricciones en servicios, orígenes y destinos depende de las reglas individuales y de la naturaleza de las interfaces a las que se aplican las listas de control de acceso. Sin embargo, donde existen este tipo de reglas, abren la posibilidad de acceso inapropiado a los sistemas. {==NOTE FOR TESTER: Discuss potential impact with the client.==}
#### Probabilidad: Medio
Es probable que muchas de las reglas identificadas permitan tráfico potencialmente no autorizado a través de los firewalls.
#### Recomendación
Se recomienda revisar las reglas del firewall y permitir únicamente el tráfico donde sea específicamente necesario. Esto debe hacerse con el objetivo de utilizar siempre un origen, destino y servicios específicos donde sea posible. Considere implementar una revisión periódica formal de las reglas del firewall para garantizar que estén actualizadas y sean lo más restrictivas posible.

Además, revise los procedimientos de gestión de cambios para garantizar que las reglas temporales o específicas de proyectos sean eliminadas una vez que ya no sean necesarias.

{==OPTION If Cisco==}Para información sobre cómo restringir de forma segura las reglas potencialmente permisivas en Cisco ASA sin afectar el tráfico legítimo, consulte el siguiente enlace:

[https://www.dionach.com/blog/cisco-asa-firewall-hardening/#restrict_permissive_rules]()
