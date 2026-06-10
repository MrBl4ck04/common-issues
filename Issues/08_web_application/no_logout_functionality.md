---
category: "APP-ATH"
cvss: "4.4"
---
### Sin Funcionalidad de Cierre de Sesión
El sitio web afectado{s||} {have||has} no cuenta con funcionalidad de cierre de sesión. Por lo tanto, los usuarios no podrán terminar su sesión, y sus cookies de sesión permanecerán activas hasta que expiren.
#### Impacto: Medio
La ausencia de funcionalidad de cierre de sesión puede impedir a los usuarios cerrar sesión en la{==s==} aplicación{==es==}, lo que podría permitir a un atacante comprometer la sesión activa del usuario.
#### Probabilidad: Bajo
Un atacante solo podría explotar este problema obteniendo acceso físico al equipo de un usuario, por ejemplo si fue dejado desatendido. {==OPTION short session expiry==} Adicionalmente, existe un tiempo limitado durante el cual las cookies de sesión permanecerían válidas. {==OPTION long session expiry==} Tenga en cuenta que se observó que las sesiones permanecen válidas durante un largo período de tiempo, lo que incrementa la probabilidad de este ataque (véase la sección {==XREF==}).
#### Recomendación
Se recomienda agregar funcionalidad de cierre de sesión a la{==s==} aplicación{==es==} web que expire e invalide las cookies de sesión de los usuarios. Las sesiones deben ser invalidadas en el lado del servidor para que no permanezcan válidas si son recreadas. La siguiente página de OWASP proporciona más información:

[https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html#logout-button]()
