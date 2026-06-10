---
category: "CNF"
cvss: "N/A"
---
### Verificación Unicast RPF Deshabilitada
El firewall{s listados a continuación no tienen|| HOSTNAME no tiene} configurada la protección uRPF (unicast reverse path) en ninguna interfaz para verificar que la dirección IP de origen de cualquier tráfico coincida con la tabla de enrutamiento. Los paquetes con direcciones IP de origen falsificadas son comunes en el tráfico malicioso, como los utilizados en ataques de denegación de servicio. Además, los atacantes podrían usar direcciones IP falsificadas para eludir las reglas del firewall y aprovechar las relaciones de confianza entre hosts.

Información adicional sobre uRPF está disponible en el siguiente artículo de Cisco:

[https://www.cisco.com/c/en/us/about/security-center/unicast-reverse-path-forwarding.html]()
#### Impacto: Medio
Con la verificación unicast RPF deshabilitada y sin ningún filtrado de red alternativo contra suplantación de identidad, un atacante podría enrutar paquetes de red utilizando una dirección de origen falsificada. Esto podría resultar en la ocultación de la ubicación e identidad del atacante en ataques de denegación de servicio o en el aprovechamiento de relaciones de confianza entre hosts.
#### Probabilidad: Bajo
El uso de direcciones IP de origen falsificadas es un método común para enmascarar la ubicación e identidad de un atacante. Sin embargo, el atacante tendría que estar en una red conectada localmente para explotar esta vulnerabilidad.
#### Recomendación
Se recomienda habilitar la protección uRPF para prevenir tráfico malicioso. Esto puede lograrse mediante el siguiente comando:

```
ip verify reverse-path interface <interface>
```
