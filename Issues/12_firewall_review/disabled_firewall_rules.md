---
category: "TBA"
cvss: "TBA"
---
### Reglas de Firewall Deshabilitadas
Una revisión de los dispositivos de firewall identificó {==several | a large number of==} reglas de firewall deshabilitadas en los siguientes dispositivos:

{==Add TABLE of devices and rules. If there are lots of rules then give a sample==}
#### Impacto: Bajo
Aunque esto no representa un riesgo de seguridad específico, las buenas prácticas indican que las reglas deshabilitadas deben revisarse periódicamente y eliminarse si ya no son necesarias. La presencia de reglas deshabilitadas podría introducir configuraciones incorrectas.
#### Probabilidad: Medio
Se identificaron numerosas reglas deshabilitadas. La presencia de reglas y entradas no utilizadas aumenta la probabilidad de que se produzca una configuración incorrecta.
#### Recomendación
Se recomienda asegurarse de que las reglas deshabilitadas se revisen periódicamente y se eliminen cuando ya no sean necesarias. Si no se hace ya, asegúrese de que esto se lleve a cabo como parte de un proceso de revisión periódica del firewall. {==OPTION if Cisco==} Consulte los siguientes enlaces sobre cómo realizar este proceso:

[https://www.dionach.com/blog/cisco-asa-firewall-hardening/#unused_rule_sets]()
[https://www.dionach.com/blog/cisco-asa-firewall-hardening/#inactive_rules]()
