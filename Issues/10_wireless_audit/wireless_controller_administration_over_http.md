---
category: "ATH"
cvss: "5.3"
---
### Administración del Controlador Inalámbrico sobre HTTP
Los portales de administración web de los controladores inalámbricos son accesibles mediante HTTP en texto claro en las URLs listadas a continuación. Esto significa que todos los nombres de usuario, contraseñas, sesiones de usuario y potencialmente cualquier información de configuración sensible serán transmitidos a través de la red en texto claro.

{==URLS==}
#### Impacto: Alto
Un atacante podría interceptar información sensible de la red local y obtener acceso a los controladores inalámbricos.
#### Probabilidad: Bajo
{==OPTION==} Dado que los dispositivos se encuentran en una red física separada del resto de la infraestructura y son utilizados con poca frecuencia por el personal de TI, es relativamente improbable que un atacante pueda interceptar información sensible.
#### Recomendación
Se recomienda forzar el cifrado mediante HTTPS con un certificado digital firmado por una Autoridad Certificadora de confianza. Esta autoridad certificadora podría formar parte de una infraestructura de clave pública interna.
