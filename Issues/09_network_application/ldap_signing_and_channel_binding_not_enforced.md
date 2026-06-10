---
category: "CNF"
cvss: "5.3"
---
### Firma LDAP y Enlace de Canal No Aplicados
La firma LDAP y el enlace de canal no están aplicados en el{||los} dominio{s||} de Active Directory {==DOMAINNAME==}. Como resultado, los sistemas que no utilizan estas características no requerirán que las comunicaciones LDAP o LDAPS sean mutuamente autenticadas. Esto puede observarse a continuación en el controlador de dominio {==XREF_HOSTNAME==}:

{==Screenshot_DC_Local_Security_Policy / Get-ItemProperty...==}
#### Impacto: Medio
Un atacante que haya interceptado con éxito una solicitud de autenticación NTLM podría retransmitirla a cualquier máquina a través de LDAP o LDAPS. Esto podría resultar en que el atacante se desplace lateralmente o eleve privilegios dentro del dominio.
#### Probabilidad: Medio
Esta debilidad requiere el uso de otro ataque, como la suplantación de protocolos de difusión, el envenenamiento DNS o la respuesta a solicitudes de autenticación NTLM.
#### Recomendación
Se recomienda aplicar la firma LDAP y el enlace de canal configurando los siguientes valores de directiva de grupo en "Require Signing" y "Always", respectivamente:

```
Computer Configuration -> Windows Settings -> Security Settings -> Security Options -> "Domain controller: LDAP server signing requirements"
```

```
Computer Configuration -> Windows Settings -> Security Settings -> Security Options -> "Domain controller: LDAP server channel binding token requirements"
```

Se puede encontrar más información sobre estas configuraciones en el artículo en la siguiente URL:

[https://support.microsoft.com/en-us/topic/2020-ldap-channel-binding-and-ldap-signing-requirements-for-windows-kb4520412-ef185fb8-00f7-167d-744c-f299a66fc00a]()

Tenga en cuenta que los clientes que no admiten el enlace de canal LDAP no podrán ejecutar consultas LDAP contra controladores de dominio que apliquen esta configuración. Por lo tanto, asegúrese de realizar la planificación y las pruebas adecuadas antes de aplicar esta directiva.
