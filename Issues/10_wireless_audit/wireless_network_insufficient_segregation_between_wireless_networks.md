---
category: "NET"
cvss: "3.4"
---
### Segregación Insuficiente entre Redes Inalámbricas
El escaneo de red desde las redes inalámbricas dentro del alcance de la prueba reveló una segregación de red insuficiente en las siguientes áreas:

{==OPTION_CAN_REACH_AND_PIVOT_VIA_OTHER_WIRELESS_NET==} Un cliente conectado a la red inalámbrica {==SSID_1==} no puede acceder a la red interna. Sin embargo, puede alcanzar la puerta de enlace predeterminada y los clientes conectados a la red inalámbrica {==SSID_2==}, desde la cual es posible alcanzar la red interna. Como resultado, un atacante que comprometa un cliente en la red inalámbrica **{==SSID_1==}** podría moverse lateralmente hacia la red interna.

{==OPTION==} Un cliente conectado a la red inalámbrica "{==SSID_1==}" puede alcanzar la puerta de enlace predeterminada y los clientes de la red inalámbrica "{==SSID_2==}", y viceversa. Ambas redes inalámbricas tienen acceso a la red interna.

{==OPTION==} Un cliente conectado a la red inalámbrica "{==SSID_1==}" puede alcanzar la puerta de enlace predeterminada y los clientes de la red inalámbrica "{==SSID_2==}", y viceversa. Ambas redes inalámbricas tienen acceso a la red interna.

{==OPION==} Consulte la tabla a continuación, que muestra qué redes inalámbricas pueden enrutar hacia otras redes: {==TABLE==}
#### Impacto: Medio
Un atacante conectado a la red inalámbrica "{==SSID==}" que comprometa un cliente de la red inalámbrica "{==SSID==}" podría acceder a la red interna. Además, la segregación insuficiente entre redes inalámbricas podría permitirle acceder y comprometer sistemas que contienen datos confidenciales.
#### Probabilidad: Bajo
Un atacante primero necesitaría obtener acceso a las redes inalámbricas. {==OPTION==} Esto podría ser posible porque las claves inalámbricas nunca han sido cambiadas (ver sección {==XREF==}) {==OPTION==} y no existe desactivación de cuentas inactivas (ver sección {==XREF==}); de todos modos, el atacante aún necesitaría comprometer otros sistemas para acceder a la red interna o a información confidencial.
#### Recomendación
Se recomienda segregar las redes inalámbricas de modo que los sistemas estén agrupados según su funcionalidad y nivel de sensibilidad. Utilizar configuraciones de VLAN, enrutamiento y firewall para habilitar flujos de tráfico estrictamente controlados.
