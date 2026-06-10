---
category: "TBC"
cvss: "TBC"
---
### Documentación de API Disponible Externamente
{==OPTION1==} La documentación de {==la API de soporte==} está disponible externamente en la siguiente URL:

{==URL e.g Swagger==}

{==URL==}
#### Impacto: Bajo
Un atacante podría descubrir la estructura de las solicitudes del sitio web, lo que podría facilitar la explotación de vulnerabilidades en la aplicación.
#### Probabilidad: Medio
{==OPTION 1==} Si bien la búsqueda de documentación de API es una técnica común entre los atacantes, se requeriría {==un token bearer válido==} para avanzar más.{==OPTION 2 and increase Impact==} La búsqueda de documentación de API es una técnica común entre los atacantes; además, se observó que varios endpoints de la API estaban disponibles sin autenticación.
#### Recomendación
Eliminar la documentación si no es necesario que esté disponible públicamente. Alternativamente, implementar una lista de permitidos para que solo las direcciones IP de confianza puedan acceder a ella.
