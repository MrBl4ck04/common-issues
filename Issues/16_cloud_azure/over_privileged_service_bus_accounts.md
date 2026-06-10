---
category: "PRV"
cvss: "N/A"
---
### Cuentas de Service Bus con Privilegios Excesivos
Una revisión de las cuentas de service bus de Azure reveló que los siguientes service buses no tienen configuradas cuentas restringidas o con privilegios reducidos. Los siguientes service buses solo tienen configurada una única política de acceso compartido ("{==POLICY_NAME==}"), que tiene control total sobre ellos:

{==SERVICE_BUSES==}

{==OPTION==}Los siguientes service buses tienen una política de acceso compartido adicional ("admin"), que también tiene control total:

{==SERVICE_BUSES==}
#### Impacto: Medio
Cualquier acceso autenticado a estos service buses se realizaría utilizando una cuenta con control total sobre ellos, incluida la capacidad de gestionarlos o reconfigurarlos. Si un sistema que utiliza estos service buses se viera comprometido, un atacante obtendría control total sobre los service buses, lo que le permitiría causar una denegación de servicio o potencialmente enviar mensajes arbitrarios o interceptar mensajes destinados a otros sistemas.
#### Probabilidad: Bajo
Un atacante necesitaría comprometer un sistema que utilice uno de los service buses para obtener acceso a ellos.
#### Recomendación
Se recomienda que, donde la aplicación no requiera derechos completos de gestión sobre los service buses, las políticas de acceso compartido creadas proporcionen únicamente los derechos mínimos requeridos por la aplicación. Además, donde sea posible, estas políticas deben aplicarse a las colas o temas individuales, en lugar de al service bus en su conjunto.
