---
category: "CNF"
cvss: "TBA"
---
### Seguridad de Puertos del Switch Deshabilitada
La seguridad de puertos del switch estaba deshabilitada en un gran número de puertos en el dispositivo{s||} indicado anteriormente. La seguridad de puertos del switch se utiliza para monitorear y restringir los dispositivos que pueden conectarse a un puerto de switch individual. El switch logra esto monitoreando las direcciones de Control de Acceso al Medio (MAC) que se originan desde el puerto de switch. Las direcciones MAC pueden especificarse para un puerto de switch en particular o pueden aprenderse dinámicamente para reducir significativamente la carga administrativa.
#### Impacto: Medio
Un atacante podría conectar dispositivos no autorizados a la red. Esto podría resultar en acceso no autorizado a recursos internos.
#### Probabilidad: Bajo
Un atacante tendría que obtener acceso a un puerto de switch sin seguridad configurada.
#### Recomendación
Se recomienda habilitar la seguridad de puertos en todos los puertos del switch donde sea posible. Además, todos los puertos del switch que no estén en uso deberían ser deshabilitados. Consulte el siguiente artículo para obtener más información:

https://www.cisco.com/c/en/us/td/docs/switches/datacenter/aci/apic/sw/2-x/Security_config/b_Cisco_APIC_Security_Configuration_Guide/b_Cisco_APIC_Security_Guide_chapter_0101.pdf
