---
category: "APP-CNF"
cvss: "N/A"
---
### Funcionalidad de Administración Insuficientemente Aislada
La funcionalidad de administración disponible en la{||s} siguiente{||s} URL{||s} está insuficientemente aislada del sitio web principal, en el sentido de que actualmente se encuentra alojada en el mismo servidor que el sitio web principal. Esto se muestra a continuación:

Sitio web principal:
{==URL==}
{==SCREENSHOT==}

Panel de administración:
{==URL==}
{==SCREENSHOT==}
#### Impacto: Medio
Las vulnerabilidades web que pueden dar lugar a ataques del lado del cliente, como el cross-site scripting reflejado {==XREF_XSS_If_Target_admins==}, y que afectan al sitio web principal{s||}, también podrían afectar al sistema de administración y facilitar a los atacantes el objetivo de usuarios privilegiados.
#### Probabilidad: Bajo
Un atacante necesitaría explotar una falla de seguridad existente en el sitio web principal{s||} para atacar la funcionalidad de administración{==OPTIONInterfacePubliclyAvailable/MultiFactorAuth==} de esta manera. {==OPTION==} Durante las pruebas no se identificaron fallas de cross-site scripting que pudieran afectar la funcionalidad de administración.
#### Recomendación
Se recomienda separar la administración de la funcionalidad del frontend, idealmente utilizando dominios separados.

{==OPTION==}Se recomienda restringir el acceso a esta funcionalidad, de modo que solo se permitan direcciones IP internas o de confianza (véase la sección {==XREF_InterfacePubliclyAvailable==}).
