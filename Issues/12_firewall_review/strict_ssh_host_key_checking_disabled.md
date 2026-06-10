---
category: "CNF"
cvss: "3.7"
---
### Verificación Estricta de Clave de Host SSH Deshabilitada
El firewall{s a continuación tienen|| HOSTNAME tiene} la verificación estricta de clave de host SSH deshabilitada. Esto significa que cuando se copia un archivo desde el firewall mediante el protocolo SCP, la clave de host no será verificada y será aceptada independientemente de si ha sido vista anteriormente o no.
#### Impacto: Medio
La verificación de clave de host SSH se utiliza para defenderse contra ataques de hombre en el medio o contra un atacante que suplante un servidor SSH válido, lo que podría permitirle obtener información sensible o explotar debilidades en el protocolo SSH. Deshabilitar esta protección aumenta la probabilidad de que dicho ataque sea exitoso.
#### Probabilidad: Bajo
Este problema sería muy difícil de explotar y requeriría que un atacante realice un ataque de hombre en el medio o suplante de otra forma a un servidor legítimo.
#### Recomendación
Se recomienda habilitar la verificación estricta de clave de host SSH con el siguiente comando:

```
ssh stricthostkeycheck
```
