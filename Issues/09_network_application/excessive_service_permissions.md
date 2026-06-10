---
category: "PRV"
cvss: "8.8"
---
### Permisos Excesivos en Servicios
Una revisión de los servicios en ejecución en el{||los} servidor{es||} afectado{s||} identificó que el{||los} siguiente{s||} servicio{s está||es están} ejecutándose como miembro del grupo "{==Domain Administrator==}".
#### Impacto: Alto
Si un atacante logra comprometer el{||los} servidor{es||}, podrá escalar sus privilegios para tomar el control de Active Directory (véase el hallazgo {==XREF==}).
#### Probabilidad: Medio
Cualquier persona que haya obtenido o tenga acceso al{||los} sistema{s||} anterior{es||} puede explotar este hallazgo.
#### Recomendación
Se recomienda revisar los permisos de los servicios siempre que sea posible y otorgarles únicamente los derechos específicos que requieren para su correcto funcionamiento. En la mayoría de los casos, la cuenta local "Network Service", o una cuenta de usuario de dominio con permisos equivalentes, será suficiente. Es probable que este proceso requiera tiempo considerable e implique una interacción significativa con los proveedores de software.
