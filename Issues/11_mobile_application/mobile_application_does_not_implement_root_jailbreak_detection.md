---
category: "MOB-TAM"
cvss: "3.1"
---
### Aplicación Móvil Sin Detección de Root/Jailbreak
{==NOTE: Issue title (change plural in the issue if both iOS/Android). This risk of this issue can be from informational up to high depending on the sensitivity of the app (i.e. monetary gain) Adjust the risk level by amending the impact only. ==}
La aplicación móvil{s do|| does} no realiza ninguna verificación de detección de {==root o jailbreak==}, por lo que {they||it} puede instalarse y ejecutarse en dispositivos {==rooted Android or jailbroken iOS==}.

Realizar {==root en dispositivos Android y jailbreak en dispositivos iOS==} es un mecanismo ampliamente conocido que permite a todas las aplicaciones instaladas por el usuario ejecutar operaciones privilegiadas que normalmente no están disponibles en la configuración predeterminada del dispositivo. Las aplicaciones que se ejecutan con privilegios root, otorgados tras {==rootear o hacer jailbreak==} a un dispositivo, tienen control total sobre el mismo y pueden acceder a cualquier recurso del dispositivo. Un atacante que comprometa un dispositivo {==rooted o con jailbreak==}, o una aplicación maliciosa que se ejecute en un dispositivo {==rooted o con jailbreak==}, puede potencialmente acceder y modificar cualquier dato que utilice la aplicación, como se muestra en la siguiente prueba de concepto {==examples==}.

{==(TRY: to read sensitive database files or dump sensitive data from memory such as credentials, visa numbers etc)==}

Para más información, consulte el siguiente enlace de OWASP:

[https://wiki.owasp.org/index.php/Mobile_Jailbreaking_Cheat_Sheet?oldid=233121]()
#### Impacto: Medio
Si un atacante tomara el control de un dispositivo {==rooted o con jailbreak==} con la aplicación {==AppName==} instalada, sería posible acceder y manipular cualquier información sensible utilizada por la aplicación. La integridad y confidencialidad de los datos utilizados por la aplicación podrían verse afectadas.
#### Probabilidad: Medio
La posibilidad de ejecutar la aplicación en dispositivos {==rooted o con jailbreak==} amplía la superficie de ataque desde la perspectiva de un usuario malicioso o de malware, aunque igualmente se requeriría comprometer el dispositivo. Un atacante también podría {==rootear o hacer jailbreak==} a un dispositivo perdido o robado y realizar las mismas acciones maliciosas.
#### Recomendación
Se recomienda modificar la aplicación para implementar mecanismos de detección y controles que impidan su ejecución en dispositivos {==Android rooteados y iOS con jailbreak==}. Para más información sobre cómo implementar estos mecanismos de detección, consulte el siguiente artículo{==s==} y la documentación oficial del dispositivo:

[https://owasp.org/www-project-mobile-top-10/2014-risks/m10-lack-of-binary-protections]()
{==OPTION ANDROID==}[https://www.dionach.com/android-binary-protection-methods]()

{==OPTION==} Alternativamente, considere mostrar un aviso cuando se detecte un dispositivo {==rooted o con jailbreak==}, destacando los riesgos potenciales de ejecutar la aplicación en dicho dispositivo.

Dado que un usuario con acceso root a un dispositivo tiene control total sobre él, es muy probable que cualquiera de estos controles pueda ser eludido, por lo que {==CLIENTNAME==} debería realizar una evaluación de riesgos para determinar si esta vulnerabilidad representa un riesgo aceptable.
