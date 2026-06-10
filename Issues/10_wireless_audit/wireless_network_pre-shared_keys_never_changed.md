---
category: "PRC"
cvss: "3.1"
---
### Claves Precompartidas de la Red Inalámbrica Nunca Cambiadas
La discusión con el personal relevante de {==CLIENTNAME==} reveló que las claves precompartidas (PSK) de WPA y WPA2 no han sido cambiadas en más de {==PERIOD==}.

Como resultado, un atacante que conozca las claves inalámbricas podría conectarse a la red inalámbrica y acceder a información sensible, o intentar comprometer servidores o estaciones de trabajo críticas. Entre los ejemplos de atacantes que podrían conocer la clave se incluyen visitantes anteriores que recibieron acceso, empleados descontentos o despedidos, o un atacante externo que recuperó la clave inalámbrica a partir de un handshake capturado.

Los siguientes SSIDs inalámbricos fueron identificados como configurados con autenticación WPA o WPA2:

```
{==SSIDLIST==}
```
#### Impacto: Alto
La falta de un cambio periódico de las claves inalámbricas aumenta la probabilidad de que lleguen a ser conocidas por un usuario malicioso. Como resultado, un atacante que conozca las claves inalámbricas podría acceder a la red interna (ver sección {==XREF==}) o atacar a otros clientes conectados a la red inalámbrica que tienen acceso a información sensible o confidencial.
#### Probabilidad: Alto
Tomando en consideración que las claves inalámbricas no han sido cambiadas en más de {==PERIOD==} y dado el tamaño de la organización, es razonable asumir que un gran número de potenciales atacantes conocen las claves inalámbricas. Además, dado que algunas de las redes inalámbricas son alcanzables desde fuera del perímetro de {==CLIENTNAME==} (ver sección {==XREF==}), un atacante podría estar más motivado para atacar la red de {==CLIENTNAME==} a través de estas redes inalámbricas, ya que es menos probable que sea detectado.
#### Recomendación
Se recomienda evaluar la migración de los mecanismos de autenticación inalámbrica del personal de WPA o WPA2 a WPA2-Enterprise. Si esto no es posible, desarrollar una política que garantice que las claves inalámbricas se cambien regularmente. Aunque no es lo ideal, esto debe hacerse cada vez que un empleado abandone la organización. Si esto no es posible, el personal relevante de {==CLIENTNAME==} debe realizar una evaluación de riesgos para establecer un período de tiempo que garantice un nivel razonable de seguridad y que también sea coherente con las operaciones de la organización.

Garantizar que los visitantes o invitados reciban su propio acceso a una red separada, y que esta disposición sea evaluada en términos de riesgos. Asegurar que la red de invitados esté restringida únicamente al acceso a Internet y que existan estrictos controles de filtrado de contenido para evitar el mal uso. Si se utiliza una clave precompartida para el acceso de visitantes, garantizar que se cambie regularmente. De lo contrario, considerar un sistema de portal cautivo con cuentas individuales proporcionadas para cada visitante.
