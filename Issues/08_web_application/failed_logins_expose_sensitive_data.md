---
category: "APP-INF"
cvss: "7.5"
report_on_external_network_test: true
---
### Los Intentos de Login Fallidos Exponen Información Sensible
Las respuestas del sistema de autenticación ante intentos de inicio de sesión fallidos incluyen información sensible que no debería estar disponible para usuarios no autenticados. Se identificó que las respuestas de error contienen {==información personal identificable (PII) del usuario / tokens MFA no utilizados / preguntas de seguridad / detalles del tipo de cuenta / rutas internas del sistema==}.

Endpoints afectados:
{==LISTOFENDPOINTS==}

{==PROOF OF CONCEPT - Include HTTP request/response showing sensitive data in error response==}
#### Impacto: Alto
Un atacante podría recopilar información sensible de usuarios de la plataforma sin autenticación previa, facilitando ataques de ingeniería social, phishing dirigido o el bypass de controles de seguridad adicionales. La exposición de tokens MFA en respuestas de error podría permitir a un atacante bypassear la autenticación multifactor.
#### Probabilidad: Alto
La explotación requiere únicamente enviar solicitudes de autenticación con credenciales conocidas o inventadas y observar las respuestas del servidor. No se requieren herramientas especializadas ni habilidades avanzadas. La información puede recopilarse de forma automatizada mediante scripts simples.
#### Recomendación
Se recomienda revisar todos los mensajes de error de autenticación para asegurarse de que no incluyan información sensible. Los mensajes de error deben ser genéricos e iguales independientemente del motivo del fallo (credenciales incorrectas, cuenta no existente, etc.). Los tokens MFA y datos personales nunca deben incluirse en respuestas de error de autenticación. Implementar logging y alertas para detección de intentos de enumeración.
