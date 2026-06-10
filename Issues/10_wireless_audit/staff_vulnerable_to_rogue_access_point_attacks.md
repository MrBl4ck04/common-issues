---
category: "CNF"
cvss: "8"
---
### Personal Vulnerable a Ataques de Punto de Acceso Falso
El personal es vulnerable a que sus credenciales sean interceptadas mediante un ataque que utiliza un punto de acceso con un SSID idéntico al de una red inalámbrica legítima, conocido como ataque "Evil Twin".

Se configuró un punto de acceso falso que transmitía el SSID "{==SSID==}" en el edificio {==LOCATION==} el {==DATE==}. Cuando un cliente se conectó al punto de acceso falso, todo el tráfico web fue redirigido al siguiente portal de inicio de sesión, que invitaba al usuario a ingresar credenciales de dominio para obtener acceso a la red.

{==SCREENSHOT_OF_PORTAL==}

{==OPTION==} El SSID "{==SSID==}" fue utilizado para la prueba de interceptación debido a tener el mayor número de clientes conectados. En general, cuantos más clientes estén conectados, mayor es la probabilidad de que una víctima se conecte al punto de acceso falso.
{==ALTERNATIVE==} Como el servicio genuino utiliza WPA2, se configuró {==OPTION==} un SSID genérico "Free Open Wireless" {==OPTION==} una ortografía incorrecta del SSID del servicio genuino como "{==SSID==}".

Durante el tiempo disponible, se obtuvieron las siguientes credenciales:

```
{==NUMBER==} veces se ingresó la contraseña de la cuenta "guest" compartida
{==NUMBER==} credenciales de usuarios de dominio fueron enviadas.
```

{==OPTION==} Las credenciales de dominio obtenidas fueron verificadas y se comprobó que una cuenta era válida, como se muestra en la imagen a continuación.
{==SCREENSHOT==}
#### Impacto: Alto
Un atacante que configure un punto de acceso falso puede capturar credenciales de usuarios de dominio e inicios de sesión de portales cautivos. Una vez obtenida esta información, puede ser utilizada para acceder a la red y los recursos de {==CLIENTNAME==}.
#### Probabilidad: Alto
Este tipo de ataque es sencillo de ejecutar y generalmente tiene una alta tasa de éxito. Aunque un atacante necesitaría tener acceso físico al sitio, podría estar más motivado para atacar las redes inalámbricas debido a la baja probabilidad de ser detectado.
#### Recomendación
Siempre que sea posible, se recomienda migrar las redes inalámbricas a WPA2 Enterprise con autenticación que utilice un certificado de servidor válido para ayudar a validar la autenticidad del servicio. Garantizar que la formación en seguridad conciencie al personal sobre la importancia de no ignorar los errores de certificado y, cuando sea posible, considerar configurar los dispositivos para que no permitan ignorar los errores de certificado.

Se recomienda instalar sistemas de prevención de intrusiones inalámbricas para monitorear constantemente el espectro de radio en busca de puntos de acceso no autorizados con SSIDs idénticos o similares.
