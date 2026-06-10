---
category: "APP-ATH"
cvss: "5.3"
report_on_external_network_test: true
---
### Mecanismo de Autenticación Débil
El sitio web en {==URL==} requiere que los usuarios ingresen su {==fecha de nacimiento y código postal==} para {==iniciar sesión==}. Esta información puede obtenerse fácilmente sobre un objetivo a través de recursos de información pública, por lo que no debe utilizarse como único medio de autenticación.
#### Impacto: Alto
Un atacante que adivine esta información podría tener acceso a documentos potencialmente sensibles, que pueden contener {==información personal==}.
#### Probabilidad: Medio
Un atacante podría obtener esta información fácilmente mediante ingeniería social o el uso de redes sociales. Sin embargo, se requeriría conocimiento previo del objetivo para llevar a cabo este ataque.
#### Recomendación
Se recomienda revisar este mecanismo de autenticación y considerar su reemplazo por un nombre de usuario y contraseña. Las contraseñas deben tener un mínimo de ocho caracteres, incluyendo números y caracteres en mayúscula, y deben almacenarse como hashes con sal utilizando algoritmos seguros de almacenamiento de contraseñas como bcrypt, scrypt y PBKDF2.
