---
category: "APP-CNF"
cvss: "5.3"
report_on_external_network_test: true
---
### Las Páginas del Sitio Web Permiten la Enumeración de Usuarios
Las páginas de {==inicio de sesión/registro/recuperación de contraseña==} del sitio web afectado muestran si {==nombres de usuario/direcciones de correo electrónico==} ya han sido registrados. Por tanto, un atacante puede adivinar o aplicar fuerza bruta a una serie de nombres para enumerar usuarios válidos.

{==PoC for each case==}
#### Impacto: Medio
Un atacante puede extraer múltiples {==nombres de usuario/direcciones de correo electrónico==} y utilizarlos para intentar un ataque de fuerza bruta contra la página de inicio de sesión. Un atacante también puede utilizar los nombres de cuentas para montar un ataque de phishing.
#### Probabilidad: Medio
Un atacante puede utilizar una herramienta de ataque automatizada para ejecutar un ataque de fuerza bruta o de diccionario contra estas páginas para encontrar {==nombres de usuario/direcciones de correo electrónico==} válidos.
#### Recomendación
{==OPTION==} Mostrar un mensaje genérico para los fallos de inicio de sesión, como "El nombre de usuario o la contraseña son incorrectos". {==OPTION==} Para la página de {==recuperación de contraseña==}, usar un mensaje como "Si el nombre de usuario ingresado es correcto, recibirás instrucciones adicionales por correo electrónico".

{==OPTION==} Mostrar un mensaje genérico para los fallos de registro indicando que el usuario recibirá más instrucciones por correo electrónico. Si la dirección de correo electrónico proporcionada es nueva, se debe enviar al usuario un enlace de confirmación para completar el registro. En los casos en que la dirección de correo electrónico ya esté registrada, se debe enviar al usuario un correo electrónico aconsejándole que realice un restablecimiento de contraseña, o que reporte el correo si no realizó la solicitud de registro.

{==OPTIONs WordPress==} Para las páginas de autor de WordPress, asegurarse de que WordPress detenga la redirección automática de URLs. Una posible solución es el uso del siguiente plugin:

[https://wordpress.org/plugins/disable-author-pages]()

Para los mensajes de aviso de inicio de sesión de WordPress, el tema de {==CLIENTNAME==} podría personalizarse para mostrar errores genéricos de inicio de sesión. Esto puede lograrse usando código similar al siguiente en el archivo "functions.php":

```
function no_wordpress_errors(){
    return 'The username or password is incorrect.';
}
add_filter( 'login_errors', 'no_wordpress_errors' );
```

Existen varios plugins de WordPress que intentan detener la recolección de usuarios. Considerar instalar el apropiado y probarlo para asegurar que esté operativo.

{==OPTION if time based==} Mitigar vulnerabilidades basadas en tiempo es un proceso complejo y difícil, ya que requiere que la funcionalidad de la aplicación retorne en tiempo constante independientemente de las entradas. Un enfoque común es forzar un tiempo aleatorio para la devolución de la página. Más información puede encontrarse en las siguientes URLs:

[https://owasp.org/www-community/controls/Blocking_Brute_Force_Attacks]()
[https://owasp.org/www-project-web-security-testing-guide/stable/4-Web_Application_Security_Testing/10-Business_Logic_Testing/04-Test_for_Process_Timing]()
