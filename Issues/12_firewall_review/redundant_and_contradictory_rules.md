---
category: "TBA"
cvss: "TBA"
---
### Reglas Redundantes y Contradictorias
La inspección de las reglas de firewall configuradas en los dispositivos reveló la presencia de varias reglas redundantes que, en algunos casos, contradicen reglas posteriores. Esto se puede apreciar en los siguientes ejemplos:

{==List each set of conflicting rules in its own table, grouped per firewall device==}

| ACL | Src Address | Src Port | Dst Address | Dst Port |
| rule | | | | |
| The above rules are redundant because of the following rule |
| rule | | | | |
#### Impacto: Medio
Las reglas de firewall contradictorias podrían permitir que tráfico no autorizado entre o salga de la red. Además, las reglas redundantes aumentan la carga administrativa y reducen el rendimiento del dispositivo. Estas también podrían incrementar la probabilidad de errores de configuración que afecten la seguridad de la red.
#### Probabilidad: Medio
Se identificaron numerosas reglas redundantes y contradictorias. Estas reglas podrían potencialmente permitir el paso de tráfico no autorizado a través del firewall.
#### Recomendación
Se recomienda revisar las reglas del firewall y eliminar las reglas contradictorias y redundantes. Considerar la implementación de una revisión periódica formal de las reglas del firewall para asegurar que estén actualizadas y restringidas en la medida de lo posible.

Adicionalmente, revisar los procedimientos de gestión de cambios para garantizar que las reglas temporales o específicas de proyectos sean eliminadas una vez que ya no sean necesarias.
