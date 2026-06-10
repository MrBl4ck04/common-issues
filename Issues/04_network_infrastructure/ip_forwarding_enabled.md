---
category: "CNF"
cvss: "4.2"
---
### Reenvío IP Habilitado
El sistema{s||} afectado{s||} tiene{n||} el reenvío IP habilitado.
#### Impacto: Medio
Un atacante podría utilizar esta configuración para enrutar paquetes a través de {estos hosts||este host} y potencialmente evadir restricciones del firewall.
#### Probabilidad: Bajo
El éxito de este ataque depende de varios factores y configuraciones que dificultan su explotación.
#### Recomendación
A menos que el host sea un router, se recomienda deshabilitar el reenvío IP. En Linux, el reenvío IP puede deshabilitarse ejecutando el siguiente comando:

```
sysctl net.ipv4.ip_forward net.ipv4.ip_forward = 0
```


{==Windows==}Para deshabilitar el reenvío IPv4 en todos los adaptadores de red de Windows, se puede utilizar el siguiente comando:

```
Set-NetIPInterface -Forwarding Disabled
```

Para otros sistemas operativos, consulte la documentación del proveedor.
