---
category: "NET"
cvss: "4.7"
---
### Evasión del Portal Cautivo de la Red Inalámbrica
La red inalámbrica "{==SSID==}" permite que cualquier cliente se conecte a ella; sin embargo, la red está configurada para utilizar un portal cautivo. Un portal cautivo es una página web con la que el usuario de una red de acceso público está obligado a interactuar antes de que se le conceda acceso a la red inalámbrica. Se encontró que el portal cautivo en uso depende de la dirección MAC de los clientes para verificar quién tiene acceso y quién no. Al falsificar una dirección MAC válida, es posible evadir el mecanismo de autenticación del portal cautivo y acceder a la red, como se muestra a continuación.

La siguiente imagen muestra la dirección MAC original del adaptador inalámbrico utilizado por el consultor para conectarse a las redes anteriores:
{==SCREENSHOT==}

Una vez conectado a una de las redes anteriores, se muestra la siguiente página de inicio de sesión al intentar acceder a cualquier sitio de Internet:
{==SCREENSHOT_OF_PORTAL==}

Para evadir esta página de inicio de sesión del portal cautivo, un usuario malicioso tendría que interceptar el tráfico de otros usuarios legítimos conectados a la red para obtener una de sus direcciones MAC, como se muestra a continuación:
{==SCREENSHOT==}

Una vez descubiertas una o más direcciones MAC válidas, un atacante procedería a suplantar una de ellas:
{==MACCHANGER_SCREENSHOT==}

Finalmente, se obtiene acceso a Internet sin necesidad de ingresar credenciales válidas:
{==GOOGLE_SCREENSHOT==}
#### Impacto: Medio
Un atacante que evada la página de inicio de sesión del portal cautivo obtendrá acceso a la red inalámbrica sin credenciales válidas, y podría potencialmente realizar actividades ilícitas que tendrían un impacto en la reputación de {==CLIENTNAME==}.
#### Probabilidad: Medio
Un usuario malicioso tendría que estar dentro del rango de señal de esta red inalámbrica y tener ciertos conocimientos técnicos para llevar a cabo el ataque descrito anteriormente. Un atacante necesitaría estar motivado para atacar a {==CLIENTNAME==} de esta manera {==OPTION_NO_INTERNAL==} ya que solo se obtendría conectividad a Internet. {==OPTION_INTERNAL_ROUTING==} dado que el acceso a recursos internos podría estar disponible si se conoce de antemano.
#### Recomendación
{==OPTION_IS_GUESTNETWORK==} No es posible prevenir la suplantación de direcciones MAC en una red de invitados sin cifrado; por lo tanto, se recomienda realizar una evaluación de riesgos sobre la prestación del servicio. Asegurar que solo los invitados utilicen el servicio, que el servicio solo permita tráfico hacia Internet y que existan precauciones contra el uso indebido. Para desalentar el uso del sistema de invitados por parte del personal, garantizar que el personal disponga de una alternativa segura y compatible, como un sistema basado en WPA2-Enterprise.

{==OPTION_IS_STAFFNETWORK==} Se recomienda utilizar una configuración más segura, como una implementación de clave precompartida para proteger la red en sí misma, como WPA2-PSK.

A largo plazo, se recomienda migrar a una alternativa segura como WPA2-Enterprise con un servidor RADIUS y un proceso de creación de cuentas de invitado para visitantes legítimos verificados.
