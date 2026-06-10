---
category: "APP-ATH"
cvss: "5.8"
---
### Cookies con Ámbito en el Dominio Padre
Las cookies listadas a continuación tienen ámbito en el dominio padre "{==PARENT==}", en lugar del dominio del sitio que las crea "{==DOMAIN==}".

```
{==COOKIES==}
```
Esto significa que las cookies serían accesibles no solo desde el dominio padre, sino también desde cualquier otro subdominio del padre. {==OPTION==} Esto incluye los siguientes subdominios:

{==LIST==}
#### Impacto: Medio
Si un atacante pudiera explotar una vulnerabilidad en el dominio padre, o en cualquier otro subdominio del padre, podría {==OPTION==} robar las cookies y así obtener acceso al sitio web{==OPTION something else sensitive, adjust impact==}.
#### Probabilidad: Bajo
Un atacante necesitaría identificar una vulnerabilidad en uno de los otros subdominios del padre para explotar este problema.
#### Recomendación
Se recomienda asegurarse de que las cookies tengan el ámbito mínimo necesario para su funcionamiento. Tenga en cuenta que si las cookies se crean sin definir explícitamente su ámbito en un dominio, tendrán ámbito en el dominio actual.
