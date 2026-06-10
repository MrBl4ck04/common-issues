---
category: "APP-ATH"
cvss: "N/A"
---
### Sin Bloqueo de Cuenta ni Complejidad de Contraseña
Durante las pruebas, no se encontró evidencia de bloqueo de cuenta tras {==NUMBER==} intentos fallidos de inicio de sesión. Además, no se aplica una política de complejidad de contraseña más allá de un mínimo de {==NUMBER==} caracteres. Esta combinación deja la aplicación web susceptible a ataques de fuerza bruta.

{==LOGINLINKS==}

{==OPTION==} Adicionalmente, se observó que la complejidad de la contraseña se aplica únicamente mediante controles del lado del cliente. Esto podría permitir a los usuarios del sitio web establecer una contraseña débil al registrarse, si tienen el soporte de JavaScript deshabilitado en su navegador.
#### Impacto: Medio
Un ataque de fuerza bruta exitoso resultaría en la exposición de datos personales.
#### Probabilidad: Medio
Un atacante necesitará conocer los nombres de usuario {==OPTION: lo cual es posible debido al problema de enumeración de usuarios (véase la sección XREF).==} Los usuarios también deberán utilizar contraseñas débiles, como palabras de diccionario o nombres comunes.
#### Recomendación
Se recomienda bloquear las cuentas durante un período corto, por ejemplo 30 minutos, si la cuenta tiene múltiples intentos fallidos de inicio de sesión, como 5 consecutivos. Alternativamente, se puede usar un mecanismo CAPTCHA robusto como Google reCAPTCHA {==OPTION (véase la sección XREFFunctionalityInsufficientlyProtectedfromAutomatedAttacks)==}, tras un número determinado de intentos fallidos. El contador de fallos debe asignarse al registro del usuario y no a la sesión del usuario.

Se recomienda aplicar contraseñas que sean suficientemente largas y complejas en función de la sensibilidad de los datos protegidos. Las recomendaciones de OWASP para la complejidad de contraseñas se pueden encontrar en la siguiente URL:

[https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html#implement-proper-password-strength-controls]()

Se recomienda considerar flexibilizar las reglas de complejidad si la contraseña se considera de longitud suficiente, permitiendo a los usuarios usar frases de contraseña largas y memorables.

{==OPTION==} Finalmente, se recomienda garantizar que las contraseñas sean validadas mediante controles del lado del servidor.
