---
category: "MOB-DST"
cvss: "9.8"
---
### Aplicación Android Contiene Credenciales Incrustadas en el Código
{==NOTA: Este problema debe ajustarse para tokens de acceso, claves de cifrado o API, u otra información sensible descubierta. Los niveles de riesgo deben ajustarse según la sensibilidad de la información.==}
Se encontró que la{||s} aplicación{||es} Android almacena{||n} credenciales incrustadas en el código fuente en texto plano. Esto puede observarse a continuación.

{==FIXME CODIFY/CLASS PATH==}

Cabe señalar que puede haber otra información sensible presente en el código fuente que no se lista anteriormente.
#### Impacto: Alto
Un atacante que obtenga acceso a estas credenciales {==podría conectarse a otros servicios de XREF_CLIENT==}. Además, la reutilización de contraseñas es muy común en las organizaciones.
#### Probabilidad: Medio
Es relativamente fácil para un atacante determinado descompilar la{||s} aplicación{||es} Android y buscar credenciales incrustadas en el código fuente.
#### Recomendación
Se recomienda evitar almacenar credenciales incrustadas u otra información sensible en el código fuente de la{||s} aplicación{||es} si es posible.

{==OPTION (Depende del Android API al que apuntan)==} Si la {==clave==} debe almacenarse localmente, se recomienda almacenarla en el Keystore del sistema. Los siguientes enlaces proporcionan más detalles:

[https://developer.android.com/reference/android/security/keystore/KeyGenParameterSpec]()
[https://source.android.com/security/keystore/]()

Además, se recomienda ofuscar el código fuente de la{||s} aplicación{||es} (ver sección {== XREF==}).
