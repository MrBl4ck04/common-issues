---
category: "ACC-FS"
cvss: "7.5"
---
### Datos Sensibles Accesibles en Recursos Compartidos de Red
Se identificaron recursos compartidos de red (SMB/CIFS) con permisos excesivamente permisivos que exponen información sensible a usuarios no autorizados. Usuarios con acceso básico a la red interna pudieron acceder a recursos compartidos que contienen {==documentos financieros / credenciales / información personal / datos de clientes / scripts de administración con contraseñas==} sin necesidad de autenticación adicional ni permisos explícitos.

Recursos compartidos afectados:
{==LISTOFSHARES==}

{==PROOF OF CONCEPT - Include share path, files found, and access level==}
#### Impacto: Alto
Un atacante con acceso a la red interna podría leer, modificar o eliminar información sensible almacenada en los recursos compartidos. La presencia de credenciales o scripts de administración con contraseñas en texto plano podría facilitar una escalación de privilegios o movimiento lateral significativo dentro de la organización.
#### Probabilidad: Alto
La explotación requiere únicamente acceso a la red interna y herramientas estándar del sistema operativo. La enumeración de recursos compartidos SMB es trivial con herramientas como `net view`, `smbclient` o `crackmapexec`, lo cual hace que esta vulnerabilidad sea fácilmente detectable y explotable por cualquier atacante con presencia interna.
#### Recomendación
Se recomienda revisar los permisos de todos los recursos compartidos de red, aplicando el principio de mínimo privilegio. Los usuarios y grupos deben tener acceso únicamente a los recursos que necesiten para realizar sus funciones. Remover el acceso de "Todos" o "Usuarios del dominio" de recursos que contengan información sensible. Adicionalmente, mover credenciales o datos sensibles a sistemas de gestión de secretos dedicados.
