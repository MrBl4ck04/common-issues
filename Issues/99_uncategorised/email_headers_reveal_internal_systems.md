---
category: "CNF"
cvss: "5.3"
---
### Los Encabezados de Correo Electrónico Revelan Sistemas Internos
Los correos electrónicos automáticos enviados por el sitio web {==URL==} tienen encabezados de correo que revelan sistemas internos, información de versiones y direcciones IP internas. Esta puede ser información útil para un atacante.

```
{==TRIMMEDHEADER==}
```
#### Impacto: Bajo
Se expone información de sistema innecesaria. {==OPTION==} Tenga en cuenta que el requisito 1.4.5 de PCI DSS establece que las direcciones IP internas no deben divulgarse.
#### Probabilidad: Medio
Para obtener esta información, alguien necesita recibir un correo electrónico automático del sitio web y examinar los encabezados del correo.
#### Recomendación
Se recomienda, si es posible, eliminar los encabezados de correo electrónico que divulguen información de sistema innecesaria en la puerta de enlace de correo hacia Internet.
