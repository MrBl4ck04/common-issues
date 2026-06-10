---
category: "MOB-ATH"
cvss: "3.2"
---
### Gestión de Sesión Insuficiente al Pausar o Detener la Aplicación
La{||s} aplicación{||es} móvil{||es} no cierra{||n} la sesión del usuario cuando la aplicación es pausada{==, por ejemplo, al cambiar entre aplicaciones, regresar a la pantalla de inicio, o cuando el usuario termina manualmente la aplicación o reinicia el dispositivo==}.
#### Impacto: Medio
Un atacante con acceso al dispositivo de un usuario podría obtener acceso a la aplicación y a la cuenta del usuario.
#### Probabilidad: Bajo
Un atacante primero necesitaría acceso físico al dispositivo de un usuario y el usuario debería haber iniciado sesión en la aplicación recientemente. Además, los usuarios pueden tener otras restricciones del dispositivo habilitadas, como un código de acceso u otro mecanismo de autenticación.
#### Recomendación
Se recomienda solicitar al usuario que se vuelva a autenticar en su cuenta cuando la aplicación se reanude.

{==OPTION==} Alternativamente, se recomienda proporcionar a los usuarios la opción de actualizar sus tokens de acceso mediante autenticación con {==huella dactilar/Touch ID==}, o un PIN.
