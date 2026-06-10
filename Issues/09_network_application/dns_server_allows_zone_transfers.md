---
category: "CNF"
cvss: "5.3"
---
### Servidor DNS Permite Transferencias de Zona
Es posible realizar una transferencia de zona del Sistema de Nombres de Dominio (DNS) en el{||los} siguiente{s||} dominio{s||} utilizando el{||los} servidor{es||} DNS indicado{s||}:

DNS Server
IP Address
{==NAMESERVER1==}
{==NAMESERVER1IP==}

Esto puede observarse en el siguiente ejemplo:

```
$ dig @{==NAMESERVER==} {==CLIENTDOMAIN==} axfr
{==OUTPUT==}
<...>
```
#### Impacto: Bajo
Los dominios y direcciones IP quedan expuestos. Esto proporciona a un atacante una gran cantidad de información sobre los sistemas externos de {==CLIENTNAME==}, y también podría utilizarse para generar una lista de sistemas que podrían emplearse en ataques de phishing contra los usuarios.
#### Probabilidad: Medio
Esta información se extrae fácilmente mediante una simple solicitud al servidor y es una técnica estándar de recopilación de información.
#### Recomendación
Se recomienda deshabilitar las transferencias de zona DNS en {este servidor||estos servidores} si es posible, o asegurarse de que solo las direcciones IP autorizadas puedan realizar transferencias de zona.
