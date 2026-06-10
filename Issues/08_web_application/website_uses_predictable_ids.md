---
category: "APP-ACC"
cvss: "4.3"
---
### El Sitio Web Utiliza IDs Predecibles
El sitio web afectado{s||} utiliza identificadores (IDs) para localizar {==objetos/campos únicos, como usuarios y pedidos==}. Estos IDs son {==numéricos==} y parecen seguir un patrón predecible, ya que son {==secuenciales==}:

{==LIST OF IDS==}
#### Impacto: Bajo
Un atacante puede extraer múltiples IDs de {==usuario==} y utilizarlos para lanzar ataques adicionales contra la aplicación web, {==como el uso de scripts automatizados para enumerar usuarios válidos del sitio web==}.
#### Probabilidad: Medio
Este problema es fácilmente identificable mediante una simple inspección de los IDs utilizados por el sitio web{s||}.
#### Recomendación
Se recomienda considerar el uso de valores aleatorios y no secuenciales para los IDs de {==usuario/sitio web==}, como un GUID (Identificador Único Global). Tenga en cuenta que algunas versiones de GUID se basan en la marca de tiempo y la dirección MAC del equipo y, por lo tanto, no son aleatorias. El siguiente artículo ofrece más información sobre las distintas versiones de GUID:

[https://en.wikipedia.org/wiki/Universally_unique_identifier#Versions]()
