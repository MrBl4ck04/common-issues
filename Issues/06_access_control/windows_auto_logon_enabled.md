---
category: "CNF"
cvss: "5.2"
---
### Inicio de Sesión Automático de Windows Habilitado
El{||Los} sistema{||s} Windows afectado{||s} {tiene||tienen} la función de inicio de sesión automático habilitada utilizando las credenciales {indicadas||siguientes}:

{==HOSTS==}

Las credenciales de inicio de sesión automático se almacenan en texto claro en las siguientes claves de registro:

```
HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Winlogon\AutoAdminLogon
HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Winlogon\DefaultPassword
```
#### Impacto: Medio
Las credenciales de dominio en texto claro están disponibles en el registro del sistema, aunque las conversaciones con el personal de TI indicaron que {las cuentas relevantes están||la cuenta relevante está} específicamente restringida{||s} para propósitos de inicio de sesión automático.
#### Probabilidad: Bajo
Las credenciales pueden obtenerse mediante inspección manual o automatizada del registro, a través de acceso físico al sistema{||s} o mediante la explotación de otra vulnerabilidad, como el registro siendo accesible remotamente. Dado que un atacante probablemente necesitaría credenciales de usuario de dominio para acceder a las credenciales de inicio de sesión automático, existe poca motivación para explotar esta vulnerabilidad.
#### Recomendación
A menos que el inicio de sesión automático sea específicamente necesario, debe deshabilitarse. Si existe un requisito de negocio específico para el uso del inicio de sesión automático, asegurarse de que las cuentas de inicio de sesión automático estén adecuadamente restringidas y monitoreadas para detectar cualquier actividad sospechosa.
