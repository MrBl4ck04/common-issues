---
category: "APP-ATH"
cvss: "N/A"
---
### Sin Funcionalidad de Cambio de Contraseña
El sitio web afectado{s||} {do|does} no proporciona funcionalidad para que los usuarios cambien sus contraseñas.
#### Impacto: Medio
Los usuarios podrían no poder cambiar su contraseña en caso de que esta sea comprometida, lo que podría permitir a un usuario no autorizado acceder a su cuenta.
#### Probabilidad: Bajo
Un atacante necesitaría comprometer una cuenta en el sitio web ya sea mediante un ataque de fuerza bruta para obtener contraseñas débiles (véase la sección {==XREF NoAccountLockoutOrPasswordComplexity==}), explotando otra vulnerabilidad en el sitio web {==such as the cross-site scripting/SQL injection vulnerability discussed in section XREF==}, o mediante un ataque de ingeniería social. Adicionalmente, un atacante podría encontrar contraseñas filtradas utilizadas en otros sitios web. {==OPTION==} Los usuarios podrían {==usar la funcionalidad de contraseña olvidada o==} contactar al servicio de soporte para restablecer sus contraseñas.
#### Recomendación
Se recomienda implementar funcionalidad que permita a los usuarios cambiar sus contraseñas. {==OPTION==} Se debe aplicar una política de complejidad de contraseñas para las nuevas contraseñas (véase la sección {==XREF==}), y se debe requerir a los usuarios que ingresen su contraseña actual para poder cambiarla.
