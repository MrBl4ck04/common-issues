---
category: "PWD"
cvss: "10.0"
report_on_external_network_test: true
---
### Acceso al Sistema con Credenciales Filtradas Válidas
Revisando filtraciones de credenciales en la deep web y en internet, se encontraron contraseñas válidas que brindan acceso al portal web del cliente. Las credenciales filtradas fueron validadas exitosamente contra el sistema, confirmando que los usuarios afectados no han cambiado sus contraseñas tras la filtración.

{==Tabla o lista de usuarios comprometidos identificados con contraseñas enmascaradas==}

Tomar en cuenta que existen múltiples fuentes de filtración de contraseñas adicionales que podrían contener más credenciales válidas.
#### Impacto: Alto
Un atacante podría llegar a tener control de las cuentas de los usuarios afectados y acceso a información privada. En caso de que esta debilidad se haga pública, puede impactar de forma crítica en la reputación de la organización e incluso derivar en pérdidas económicas significativas.
#### Probabilidad: Medio
Las filtraciones de credenciales se encuentran disponibles en internet y en la deep web, y son fácilmente obtenibles y al alcance de cualquier persona con conocimientos básicos.
#### Recomendación
- Revisar continuamente las filtraciones de credenciales mediante servicios como Have I Been Pwned o soluciones similares.
- En caso de encontrar credenciales válidas, comunicarse de inmediato con los usuarios afectados para que cambien sus contraseñas.
- Reforzar la política de uso de contraseñas, obligando a los usuarios a cambiarlas periódicamente y prohibiendo la reutilización.
- Implementar autenticación multifactor (MFA) para reducir el impacto de credenciales comprometidas.
