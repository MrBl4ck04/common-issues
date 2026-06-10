---
category: TBA
cvss: TBA
---
### Autenticación NTLM Soportada de Forma Externa
El{/los} servidor{es||} {==web o de correo==} listado{s||} anteriormente soporta{n||} autenticación NTLM a través de Internet. La autenticación con el protocolo NTLM requiere que el servidor devuelva información interna a usuarios no autenticados, incluyendo el nombre de host interno del servidor y el dominio de Active Directory. La siguiente solicitud recupera el desafío de autenticación NTLM:

{==curl -I URL --ntlm --user ':'==}

Al decodificar el desafío se revela información del dominio que de otro modo no estaría expuesta a usuarios externos:

{==echo TlRMTVNTUAAC... | ntlmdecoder.py==}
#### Impacto: Bajo
Se divulga información innecesaria del sistema que podría ser útil a un atacante al preparar ataques contra hosts internos.
#### Probabilidad: Medio
La recopilación de información interna es una parte habitual de la estrategia de ataque contra una organización, especialmente con el objetivo de obtener información relacionada con Active Directory. Existen herramientas públicas disponibles para identificar servicios que requieren autenticación.
#### Recomendación
Se recomienda deshabilitar la autenticación NTLM en los servicios accesibles externamente. Para obtener más información sobre la configuración de la autenticación NTLM de Windows en IIS, consulte la siguiente orientación:

[https://docs.microsoft.com/en-us/previous-versions/windows/it-pro/windows-server-2012-R2-and-2012/hh831496(v=ws.11)#windows-authentication]()
[https://docs.microsoft.com/en-us/iis/configuration/system.webserver/security/authentication/windowsauthentication/]()
