---
category: "APP-ATH"
cvss: "2.2"
---
### Nombres de Usuario Almacenados en Cookies
El sitio web afectado almacena el nombre de usuario del usuario en una cookie, como se muestra a continuación:

```
{==COOKIENAME=username==}
```
#### Impacto: Medio
Un atacante que acceda a esta cookie podría recolectar nombres de usuario válidos que luego podrían ser utilizados en ataques adicionales contra el sitio web. Adicionalmente, si el contenido de la cookie es aceptado como válido por alguna funcionalidad de la aplicación, esto podría dejar la aplicación vulnerable a problemas de control de acceso.
#### Probabilidad: Bajo
Un atacante necesitaría estar en la misma red que la víctima para interceptar el tráfico al cruzar la red compartida, o tener acceso al navegador del usuario. {==OPTION==} La aplicación parece utilizar esta cookie únicamente para recordar el nombre de usuario en la página de inicio de sesión, y la modificación del valor de la cookie no afectó la sesión ni los permisos del usuario.
#### Recomendación
Se recomienda, en la medida de lo posible, no incluir el nombre de usuario en las cookies y almacenarlo únicamente en la sesión del usuario. Si el nombre de usuario se almacena en una cookie, asegurarse de que sea tratado como no confiable y que solo se utilice para recordar el nombre de usuario en la página de inicio de sesión, o funcionalidad similar.
