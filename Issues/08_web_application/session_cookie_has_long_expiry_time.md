---
category: "APP-ATH"
cvss: "4.4"
---
### Cookie de Sesión con Tiempo de Expiración Prolongado
El sitio web afectado presenta una gestión de sesiones insuficiente, ya que las sesiones permanecen activas durante más de {==NUMBER==} horas y la cookie de sesión tiene un tiempo de expiración fijo válido por {==EXPIRES TIME==}.

```
{==SESSION COOKIE==}
{==EXPIRES DATE==}
```
#### Impacto: Medio
Si un usuario del sitio web dejara su sesión activa, un atacante que obtenga acceso al navegador del usuario, ya sea mediante acceso físico o remoto a su equipo, o explotando otras vulnerabilidades como cross-site scripting, podría retomar la sesión o acceder a sus datos.
#### Probabilidad: Bajo
Un atacante necesitaría obtener acceso físico o lógico al equipo de la víctima.
#### Recomendación
Se recomienda finalizar las sesiones tras un período apropiado de inactividad, por ejemplo {==diez minutos==}. Esto debe implementarse mediante funcionalidad del lado del servidor y no depender de cookies o scripts del lado del cliente.
