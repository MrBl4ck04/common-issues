---
category: "NET"
cvss: "5.4"
---
### Red Inalámbrica Abierta
Durante las pruebas, se encontró que las siguientes redes inalámbricas son abiertas, ya que no se requiere autenticación para acceder a la red:

```
{==LISTOFSSIDS==}
```
#### Impacto: Alto
Cualquier persona puede acceder a estas redes inalámbricas y realizar actividades maliciosas. Por ejemplo, un atacante podría interceptar el tráfico y obtener credenciales u otra información sensible.
#### Probabilidad: Alto
Cualquier persona puede acceder a estas redes inalámbricas dado que no se requiere autenticación. Existen herramientas de fácil acceso que podrían utilizarse para interceptar y analizar el tráfico que circula por la red inalámbrica.
#### Recomendación
{==OPTION_NOT_GUEST==} Asegurar la conexión inalámbrica utilizando un mecanismo robusto como WPA2-Enterprise.
{==OPTION_GUEST==} Asegurar la conexión inalámbrica con un método de cifrado fuerte como WPA2. Además, garantizar que las políticas de {==CLIENTNAME==} prohíban el uso de la red de invitados sin cifrado en dispositivos corporativos.
