---
category: "CNF"
cvss: "4.6"
---
### IPv6 Habilitado Pero Sin Configurar
IPv6 está habilitado en el sistema{s||} revisado; sin embargo, no parece estar en uso. Por ejemplo, en el servidor {==SYSTEM==}, la interfaz de red tiene una dirección IPv6 local, como se muestra a continuación:

```
$ ifconfig
{==OUTPUT==}
```

Sin embargo, la inspección de las estadísticas de paquetes en ip6tables indicó que estas direcciones nunca fueron utilizadas y que todo el tráfico fue enviado y recibido a través de las direcciones IPv4.

```
$ ip6tables -L -n -v
<...>
Chain INPUT (policy ACCEPT 0 packets, 0 bytes)
Chain OUTPUT (policy ACCEPT 0 packets, 0 bytes)
```

{==OPTION==} Tenga en cuenta que no se configuraron reglas de firewall IPv6 en el host y, por lo tanto, cualquier tráfico IPv6 estaría permitido.
#### Impacto: Medio
Existen varios ataques a nivel de red que utilizan IPv6, algunos de los cuales están diseñados para atacar sistemas que tienen IPv6 habilitado pero no completamente configurado. Además, las funciones de seguridad como los firewalls podrían no estar configuradas con reglas adecuadas para restringir el tráfico IPv6.
#### Probabilidad: Bajo
Un atacante necesitaría obtener acceso a la red local en la que están alojados los sistema{s||} para comunicarse con ellos a través de IPv6.
#### Recomendación
Se recomienda deshabilitar IPv6 en el servidor añadiendo la siguiente línea a /etc/sysctl.conf:

```
net.ipv6.conf.all.disable_ipv6 = 1
```
