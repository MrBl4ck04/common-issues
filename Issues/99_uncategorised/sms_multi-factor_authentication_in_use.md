---
category: "TBA"
cvss: "TBA"
---
### Autenticación Multifactor mediante SMS en Uso
El servicio en {==URL==} está configurado para utilizar autenticación multifactor (MFA) por SMS como parte del proceso de {==LOGIN||UPDATE==}, que presenta varias debilidades de seguridad conocidas.

Las fallas en el proceso de autenticación por SMS están siendo explotadas activamente por atacantes en un intento de obtener acceso a los códigos de verificación de las víctimas. Los ataques incluyen el compromiso del protocolo de comunicaciones Sistema de Señalización 7 (SS7) utilizado por las redes móviles, que proporciona al atacante la capacidad de interceptar o suplantar mensajes SMS, y los ataques de "SIM swap" que intentan tomar el control de la cuenta del titular de la SIM, permitiendo al atacante recibir mensajes SMS destinados a la víctima.

La explotación de cualquiera de estas vulnerabilidades puede resultar en la interceptación de códigos de verificación SMS, lo que puede permitir a un atacante eludir la protección MFA y realizar acciones no autorizadas en nombre del usuario.

Más información sobre las debilidades del uso de SMS como mecanismo de MFA está disponible en la siguiente URL:

[https://www.ncsc.gov.uk/guidance/protecting-sms-messages-used-in-critical-business-processes]()
#### Impacto: Medio
Un atacante que pueda interceptar u obtener códigos de verificación SMS, o de otro modo comprometer el proceso de verificación por SMS, podría eludir las protecciones ofrecidas por MFA, permitiendo al atacante {acceder a la cuenta de la víctima||realizar acciones sensibles en nombre de la víctima}, lo que podría llevar al compromiso total del sistema de {==CLIENT==}.
#### Probabilidad: Bajo
Aunque las fallas en la verificación por SMS son relativamente conocidas, su explotación no es trivial. Un atacante necesitaría ser técnicamente competente y estar suficientemente motivado para atacar a los usuarios de {==CLIENT==} de esta manera{==, and a lack of immediate financial reward is likely to deter most attacks==}. Un atacante también necesitaría haber obtenido un nombre de usuario y contraseña válidos para la cuenta objetivo o haber eludido la etapa de autenticación inicial para explotar las debilidades en el proceso de verificación por SMS.
#### Recomendación
Se recomienda considerar implementar y permitir a los usuarios elegir mecanismos de MFA más sólidos, como los proporcionados por una aplicación de autenticación, en lugar de SMS. Estos mecanismos más seguros deben estar habilitados por defecto, con una advertencia notificando al usuario sobre los riesgos asociados si decide usar SMS. Ejemplos de aplicaciones de autenticación de terceros incluyen Google Authenticator, Duo y Microsoft Authenticator, y algunos gestores de contraseñas como LastPass también ofrecen un servicio similar.

{==OPTION==} Alternativamente, si MFA solo se requiere para el personal de {==CLIENT==}, considerar emitir tokens de hardware a los usuarios en lugar de códigos de verificación por SMS.
