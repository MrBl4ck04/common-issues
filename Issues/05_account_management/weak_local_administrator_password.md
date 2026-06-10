---
category: "PWD"
cvss: "8.1"
---
### Contraseña Débil del Administrador Local
Se observó que la cuenta local "Administrator" en el sistema{s||} afectado{s||} utilizaba la misma contraseña ({==MASKED PASSWORD==}). Esta contraseña era muy débil y sería adivinada rápidamente por alguien con conocimiento básico de {==CLIENTNAME==}.
Nótese que es probable que esta cuenta también esté en uso en otros sistemas que no estaban dentro del alcance de las pruebas.
#### Impacto: Medio
Cualquier persona que adivine esta contraseña podría tomar rápidamente el control total de los sistemas afectados. Esto podría resultar en un mayor compromiso dependiendo del rol del sistema afectado.
#### Probabilidad: Alto
La contraseña de la cuenta local "Administrator" en los sistemas afectados sería adivinada rápidamente por alguien con conocimiento básico de {==CLIENTNAME==}.
#### Recomendación
Se recomienda deshabilitar la cuenta local "Administrator" si no es necesaria. Alternativamente, implemente la Solución de Contraseña de Administrador Local de Windows (Windows LAPS), que cambia automáticamente la contraseña del Administrador a una contraseña única y robusta en cada sistema, cambia la contraseña cada dos semanas y almacena las contraseñas en Active Directory. Consulte el siguiente artículo para más información:

[https://learn.microsoft.com/en-us/windows-server/identity/laps/laps-overview]()
