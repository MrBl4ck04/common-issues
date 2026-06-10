---
category: TBA
cvss: TBA
---
### Macros de Microsoft Office Pueden Ser Habilitadas
Una revisión del equipo {==laptop==} mostró que las macros de Microsoft Office pueden ser permitidas y ejecutadas. Aunque las macros están actualmente deshabilitadas por defecto, el usuario puede habilitarlas, como se muestra a continuación:

{==PoC==}

Como resultado, cualquier macro maliciosa contenida en documentos de Microsoft Office podría ejecutar código arbitrario en segundo plano sin que el usuario sea consciente de ello.
#### Impacto: Alto
Código malicioso podría ejecutarse a través de documentos de Microsoft Office enviados a los usuarios. Esto podría permitir a un atacante remoto comprometer {==the host==} y obtener un punto de acceso inicial en la red interna, lo que le permitiría comprometer sistemas y datos adicionales.
#### Probabilidad: Bajo
Aunque se mostrarán advertencias de seguridad, un atacante podría engañar a los usuarios para que habiliten contenido malicioso. Este ataque requeriría un elemento de ingeniería social para tener éxito.
#### Recomendación
Si las macros no son específicamente necesarias, deben deshabilitarse completamente aplicando la configuración "Deshabilitar todas las macros sin notificación" en "Archivo > Opciones > Centro de confianza > Configuración del Centro de confianza > Configuración de macros" para todo el software de Microsoft Office. Consulte el siguiente artículo para obtener más información:

[https://www.microsoft.com/en-us/security/blog/2016/03/22/new-feature-in-office-2016-can-block-macros-and-help-prevent-infection/?source=mmpc]()

Finalmente, el siguiente artículo del NCSC proporciona orientación detallada para mitigar el riesgo de las macros en entornos corporativos:

[https://www.ncsc.gov.uk/guidance/macro-security-for-microsoft-office]()
