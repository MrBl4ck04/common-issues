---
category: "CNF"
cvss: "2"
---
### Claves de Failover Sin Configurar
El firewall{s a continuación están|| HOSTNAME está} configurado en pares de failover para proporcionar resiliencia ante fallos de hardware; sin embargo, no se han configurado claves de failover en ninguno de los firewalls.

Las claves de failover se utilizan para autenticar los dispositivos en un par de failover y también pueden proporcionar cifrado del tráfico entre ellos. La siguiente documentación de Cisco ofrece información adicional sobre las claves de failover:

[https://www.cisco.com/c/en/us/td/docs/security/asa/asa-command-reference/A-H/cmdref1/f1.html#failover_ipsec_pre-shared-key]()
#### Impacto: Medio
Un atacante que obtenga acceso físico a los dispositivos podría obtener una copia de la configuración suplantando a uno de los miembros del par de failover. Esto podría incluir información sensible, como las PSK de túneles VPN.
#### Probabilidad: Bajo
Un atacante necesitaría acceso físico a los dispositivos y tendría que interrumpir el par de failover para llevar a cabo este ataque.
#### Recomendación
Se recomienda configurar el tráfico de failover cifrado y autenticado mediante el siguiente comando:

```
failover ipsec pre-shared-key 8 <encrypted password>
```
