---
category: "APP-ATH"
cvss: "4"
---
### El Inicio de Sesión Utiliza la Sesión Existente
Cuando un usuario inicia sesión en el sitio web afectado{s||}, no se crea un nuevo identificador de sesión. Esto significa que la aplicación es vulnerable a la fijación de sesión. Si un atacante puede obtener o preestablecer la cookie de sesión en el navegador de la víctima antes de que esta inicie sesión, el atacante puede usarla para obtener una sesión autenticada.
#### Impacto: Medio
Si un atacante puede secuestrar la sesión de un usuario, el atacante iniciará sesión como dicho usuario y podrá acceder{== o modificar==} información confidencial o personal.
#### Probabilidad: Bajo
Generalmente, un atacante necesitará tener acceso al equipo que utiliza la víctima para establecer la cookie y luego copiarla, antes de que la víctima use el sitio web.
#### Recomendación
Se recomienda crear una nueva sesión cuando el usuario inicia sesión. Esto puede hacerse abandonando la sesión anónima y creando una nueva. El siguiente artículo ofrece más información:

{==PHP==} [https://php.net/manual/en/function.session-regenerate-id.php]()
{==ASPNet==} [https://docs.microsoft.com/en-gb/dotnet/api/system.web.sessionstate.httpsessionstate.abandon]()
