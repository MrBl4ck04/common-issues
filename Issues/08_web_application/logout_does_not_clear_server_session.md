---
category: "APP-ATH"
cvss: "4"
---
### El Cierre de Sesión No Elimina la Sesión del Servidor
La{==s==} función{==es==} de cierre de sesión del sitio web afectado{s||} {does|do} not {==eliminar la sesión del usuario en el servidor / invalidar los tokens bearer del usuario en el servidor, en el sentido de que los tokens permanecen activos==}. {==When a user clicks the "Logout" link, they are redirected to the "logon.aspx" page, and their session cookie is removed==}. Sin embargo, la sesión no finaliza en el servidor, lo que significa que si la cookie de sesión es recreada, la sesión del usuario sigue activa.

{==OPTIONBearers: Change title to -> Logout Does Not Invalidate Bearer Tokens, remove this note==}
#### Impacto: Medio
Un atacante que obtenga acceso a {==un ID de sesión / un token bearer de API==} seguirá pudiendo continuar la sesión del usuario, incluso después de que el usuario original haya cerrado sesión en el sitio web.
#### Probabilidad: Bajo
Un atacante tendría que obtener acceso a {==un ID de sesión / un token bearer de API==} válido, ya sea mediante un ataque de intermediario (man-in-the-middle) o explotando otra vulnerabilidad en el sitio web. {==OPTION==}Las {==sesiones / los tokens bearer==} del sitio web expiran tras 24 horas.
#### Recomendación
Se recomienda garantizar que {==la sesión del lado del servidor finalice / los tokens bearer de API sean invalidados==} cuando el usuario cierre sesión.
