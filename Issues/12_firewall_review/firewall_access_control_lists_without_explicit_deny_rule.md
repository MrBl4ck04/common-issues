---
category: "CNF"
cvss: "N/A"
---
### Listas de Control de Acceso del Firewall Sin Regla de Denegación Explícita
Las siguientes listas de control de acceso del firewall no contenían una regla de denegación explícita al final de los conjuntos de reglas. Los dispositivos de red capaces de realizar filtrado de red generalmente descartan todo el tráfico que no coincide con ninguna de las reglas de filtrado configuradas. Sin embargo, este tráfico tampoco suele registrarse cuando ninguna regla de filtrado aplica, lo que dificulta la identificación de tráfico malicioso o mal configurado.

{==List ACLs per device==}
#### Impacto: Medio
La falta de registro del tráfico que no coincide con ninguna regla de firewall definida podría dificultar la identificación de ataques de reconocimiento de red contra la infraestructura.
#### Probabilidad: Bajo
Cualquier tráfico de red que no coincida con ninguna regla de filtrado no será registrado.
#### Recomendación
Se recomienda agregar una regla de denegación final a todos los conjuntos de reglas de acceso del firewall con el registro habilitado. Para información sobre cómo hacerlo tanto por interfaz gráfica como por línea de comandos, consulte el siguiente enlace:

{==OPTION if Cisco==}[https://www.dionach.com/blog/cisco-asa-firewall-hardening/#deny_all_rule]()
