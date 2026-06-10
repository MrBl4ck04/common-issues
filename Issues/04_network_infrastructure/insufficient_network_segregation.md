---
category: "NET"
cvss: "6.1"
---
### Segregación de Red Insuficiente
{==OPTION1==}La red interna de {==CLIENTNAME==} no cuenta con segregación suficiente ni con una separación clara de los sistemas según su nivel de sensibilidad. Como resultado, un atacante con acceso a la red interna podría lanzar ataques adicionales contra servidores o aplicaciones sensibles.
{==OPTION2==}La red interna de {==CLIENTNAME==} está separada en distintas subredes. Sin embargo, no existe segregación entre estas subredes ni una separación clara de los sistemas según su nivel de sensibilidad. Por lo tanto, un atacante que comprometa un host en cualquiera de estas subredes obtendrá acceso sin restricciones a todas las redes y recursos internos de {==CLIENTNAME==}.
#### Impacto: Medio
Un atacante que comprometa un sistema interno obtendrá acceso sin restricciones a la red interna de {==CLIENTNAME==}. Esto podría permitirle acceder y comprometer sistemas clave para obtener acceso a datos confidenciales. {==OPTION==} Además, se observó que los protocolos de difusión estaban habilitados (ver sección {==XREF_Broadcast_Protocols==}), lo que brinda al atacante la oportunidad de capturar hashes NTLM para descifrarlos o ejecutar ataques de relay SMB.
#### Probabilidad: Medio
Un atacante necesitaría acceso a la red interna para explotar este problema. Por ejemplo, este ataque puede ser realizado por un empleado descontento, a través de un sistema interno comprometido, por medio de {==OPTION==} la red inalámbrica de invitados o al obtener acceso físico a las instalaciones de {==CLIENTNAME==}.
#### Recomendación
Se recomienda segmentar la red interna de modo que los sistemas estén agrupados según su funcionalidad y nivel de sensibilidad. Se deben utilizar configuraciones de VLAN, enrutamiento y firewall para habilitar flujos de tráfico estrictamente controlados. Se debe garantizar que los sistemas que procesan, almacenan o transmiten datos estén debidamente aislados y que el acceso esté estrictamente controlado.

El uso de jump boxes o bastion hosts puede emplearse para permitir el acceso administrativo a sistemas en un entorno segmentado de forma controlada. Consulte el siguiente artículo del NCSC para obtener más información:

[https://www.ncsc.gov.uk/collection/secure-system-administration/protect-your-administration-interfaces]()
