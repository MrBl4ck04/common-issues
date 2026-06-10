---
category: "APP-CNF"
cvss: "N/A"
---
### GraphQL Permite Consultas de Introspección
{Los endpoints||El endpoint} de GraphQL {permiten||permite} consultas de introspección para enumerar los esquemas de las APIs consumidas por la aplicación web {==APPLICTION_NAME==}. {Los endpoints||El endpoint} {exponen||expone} información relacionada con las consultas, mutaciones, suscripciones y tipos de datos disponibles, como se muestra en el siguiente ejemplo:

{==POST URL}
```
Introspection Query Response
```
#### Impacto: Bajo
Se expone información que podría ser útil para un atacante en la explotación de otras vulnerabilidades en {las||la} API{||s}. {==OPTION==}Sin embargo, no se encontraron consultas sensibles dentro del período de prueba.
#### Probabilidad: Alto
La introspección es una característica bien documentada de las APIs GraphQL y sería descubierta rápidamente por un atacante.
#### Recomendación
Se recomienda asegurar que {las||la} API{||s} GraphQL no permita{||n} la introspección. Las implementaciones pueden variar; sin embargo, los frameworks comunes generalmente proporcionan una opción para deshabilitar la introspección. Puede encontrarse más información en la siguiente URL:

[https://cheatsheetseries.owasp.org/cheatsheets/GraphQL_Cheat_Sheet.html#introspection-graphiql]()
