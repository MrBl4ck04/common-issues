---
category: "CNF"
cvss: "9.0"
---
### Compromiso de Dominio mediante Active Directory Certificate Services
Se identificó que Active Directory Certificate Services (AD CS) se encuentra desplegado en el dominio {==XREF_DOMAIN==}. AD CS es la implementación de Microsoft de una infraestructura de clave pública (PKI) y ofrece diversas funcionalidades, incluyendo cifrado del sistema de archivos, firmas digitales y autenticación de usuarios del dominio.

Sin embargo, el despliegue de AD CS puede exponer el dominio de Active Directory a una gran cantidad de vulnerabilidades críticas relacionadas con el endurecimiento insuficiente del servidor de Autoridad de Certificación (CA) y la mala configuración de plantillas de certificados. Estos problemas podrían permitir a un usuario de dominio con privilegios bajos escalar sus privilegios hasta alcanzar el nivel de administrador de dominio, resultando en el compromiso total del dominio de Active Directory. La herramienta {==PSPKIAudit/Certify==} fue ejecutada contra el dominio {==XREF_DOMAIN==} y reportó múltiples problemas de seguridad relacionados con AD CS, tal como se resume en la siguiente tabla.

| Host | Componente Vulnerable | Vulnerabilidad | Referencia |
| SRV1-HOST | Autoridad de Certificación: AUTH01 | Retransmisión NTLM a Endpoints HTTP de AD CS | ESC8 |
| SRV2-HOST | Plantilla de Certificado: TemplateName | Plantillas de Certificado Mal Configuradas | ESC1 |
|  |  |  |  |

{==SELECT OR EXPLAIN THE RELEVANT ESC#. Please make sure to amend the below ACCORDINGLY. They are just examples and will need modifications, especially if you have several vulnerable ESC==}
{==OPTION ESC1. MAKE SURE YOUR AMEND THE BELOW WITH THE MISCONF ON YOUR DOMAIN. The below is just an example==}
Vulnerabilidad en Plantilla de Certificado (ESC1) {==Add this and underline to make it a small title if you list several ESC==}
La combinación de las siguientes configuraciones en la plantilla de certificado "{==XREF_TemplateName==}" permite a cualquier usuario del dominio escalar sus privilegios y tomar el control total del dominio {==XREF_DomainName==}:

- La Autoridad de Certificación ({==XREF_SRV_CA==}) otorga derechos de inscripción a usuarios con privilegios bajos.
- Los usuarios con privilegios bajos que son miembros del grupo "Domain Users" {==OPTION or "Domain Computers"==}{==s==} tienen permitido solicitar un certificado.
- La aprobación del gestor está deshabilitada.
- No se requieren firmas autorizadas.
- Se define un Extended Key Usage (EKU) para {==autenticación de cliente (OID 1.3.6.1.5.5.7.3.2)==}.
- Se permite a los solicitantes especificar un Subject Alternative Name (SAN) en una solicitud de firma de certificado (CSR).

Por lo tanto, dado que esta plantilla de certificado se utiliza para autenticación de cliente y autoriza al solicitante a especificar el "Subject Name" del certificado, esto permite a un atacante con una cuenta de dominio solicitar un certificado de autenticación válido en nombre de cualquier usuario del dominio, incluidos los usuarios con altos privilegios. {==OPTION==} Una prueba de concepto de este ataque fue descrita en la sección de ruta de explotación ({==XREF==}) y demostró cómo un atacante puede tomar el control total del dominio {==XREF_DomainName==}. {==OPTION 2: Include your Poc below==}

{==OPTION ESC4==}
Vulnerabilidad en Plantilla de Certificado (ESC4) {==Add this and underline to make it a small title if you list several ESC==}
El resultado anterior muestra que la plantilla de certificado "{==XREF_TEMPLATE==}" gestionada por la autoridad de certificación "{==XREF_CA==}" en el host {==XREF_HOST==} tiene control de acceso insuficiente, ya que el grupo "{==Authenticated Users==}" tiene derechos de {=="FullControl" y "Write"==} sobre esta plantilla.

Las plantillas de certificado se utilizan para definir todas las configuraciones que una autoridad de certificación necesita para generar un certificado válido. Por lo tanto, cualquier usuario del dominio con derechos de "FullControl" y "Write" puede modificar la plantilla de certificado "{==XREF_TEMPLATE==}" en un intento de escalar sus privilegios y tomar el control total del dominio de Active Directory.

Por ejemplo, un usuario malicioso del dominio puede habilitar la autenticación de cliente en la plantilla de certificado "{==XREF_TEMPLATE==}" modificando el Extended Key Usage (EKU). El usuario malicioso podrá entonces solicitar un certificado de la autoridad de certificación {==XREF_CA==} y utilizarlo para autenticarse en cualquier sistema dentro del dominio {==XREF_DOMAIN==} donde esté autorizado.

Además, las plantillas de certificado contienen una configuración llamada Subject Alternative Name (SAN) que, si está habilitada, permite al solicitante especificar para quién se emitirá el certificado. Se observó que la plantilla vulnerable "{==XREF_TEMPLATE==}" tiene esta configuración habilitada, lo que significa que el atacante puede solicitar un certificado en nombre de cualquier usuario del dominio y utilizarlo para iniciar sesión en sistemas arbitrarios. La explotación exitosa de esta mala configuración permitiría a los atacantes suplantar a un administrador de dominio, resultando en el compromiso total del dominio {==XREF_DOMAIN==}.

{==POC==}
{==OPTION_CAVEAT_NO_EXPLOITATION_ESC4==} Nótese que, debido a la posible interrupción que podría causar modificar una plantilla de certificado en uso activo, Dionach no intentó explotar este problema. Sin embargo, una mala configuración similar ha sido reproducida internamente en un entorno de pruebas y explotada exitosamente para obtener privilegios administrativos completos en el dominio de Active Directory.

{==POC==}
{==OPTION ESC7==}
Vulnerabilidad en Autoridad de Certificación ESC7 {==Add this and underline to make it a small title if you list several ESC==}
El resultado anterior muestra que la autoridad de certificación "{==XREF_SRV_CA==}" tiene control de acceso insuficiente, ya que el grupo "{==Authenticated Users==}" tiene derechos de {=="ManageCA/ManageCertificates"==}.
Un usuario o grupo con dichos derechos tiene permitido:
- realizar modificaciones en la Autoridad de Certificación.
- habilitar o deshabilitar plantillas de certificado.
- solicitar, aprobar, emitir y recuperar certificados en nombre de cualquier usuario, incluyendo cualquier Administrador de Dominio.

Si un atacante logra comprometer una cuenta con derechos de ManageCA o ManageCertificates, podrá habilitar la plantilla de certificado SubCA que está presente por defecto (aunque deshabilitada) y utilizarla para solicitar un certificado para un administrador de dominio, resultando en un compromiso total.

{==OPTION ESC8==}
Vulnerabilidad en Autoridad de Certificación (ESC8) {==Add this and underline to make it a small title if you list several ESC==}
Se identificó que la autoridad de certificación "{==XREF_SRV_CA==}" expone interfaces de inscripción de certificados basadas en HTTP, las cuales son vulnerables a ataques de retransmisión NTLM.

Si un atacante logra retransmitir una conexión de autenticación NTLM a estas interfaces de inscripción web, podrá suplantar la cuenta y solicitar un certificado de autenticación de cliente basado en una plantilla de certificado válida, como las plantillas predeterminadas "User" o "Machine".

{==POC==}
{==OPTION ESC11==}
Vulnerabilidad en Autoridad de Certificación (ESC11) {==Add this and underline to make it a small title if you list several ESC==}
Se identificó que la autoridad de certificación "{==XREF_SRV_CA==}" expone interfaces de inscripción de certificados basadas en RPC, las cuales son vulnerables a ataques de retransmisión NTLM. El servidor que aloja la autoridad de certificación afectada también tiene la firma SMB deshabilitada "{==XREF_SMB_SIGN==}".

Si un atacante logra retransmitir una conexión de autenticación NTLM a estas interfaces de inscripción RPC, podrá suplantar la cuenta y solicitar un certificado de autenticación de cliente basado en una plantilla de certificado válida, como las plantillas predeterminadas "User" o "Machine".


{==POC==}

{==OPTION ESC6 TO DO==}

Una descripción completa de las malas configuraciones {==ESC_XREF==} puede encontrarse en la siguiente publicación:

[https://posts.specterops.io/certified-pre-owned-d95910965cd2]()
#### Impacto: Alto
Las malas configuraciones observadas en AD CS permiten a los atacantes generar un certificado válido en nombre de cualquier usuario {==OPTION==} o cuenta de equipo, incluyendo cuentas de administrador de dominio. Esto podría aprovecharse para obtener acceso a sistemas críticos como un controlador de dominio, resultando en el compromiso total del dominio {==XREF_Domain==}.
#### Probabilidad: Medio
Cualquier usuario de dominio con bajos privilegios puede explotar estas malas configuraciones. AD CS es un objetivo común dentro de Active Directory y será un foco principal para los atacantes. Además, existen herramientas públicas disponibles para detectar y explotar este problema.
#### Recomendación
{==OPTION ESC6==} Deshabilitar EDITF_ATTRIBUTESUBJECTALTNAME2 en la autoridad de certificación ejecutando el siguiente comando con privilegios administrativos:

```
certutil -config "{==CA_HOST\CA_NAME==}" -setreg policy\EditFlags - EDITF_ATTRIBUTESUBJECTALTNAME2

Get-Service -ComputerName {==CA_HOST==} certsvc | Restart-Service -Force
```

Si esta configuración no puede deshabilitarse, habilitar las aprobaciones del gestor para cualquier plantilla de certificado que permita autenticación de dominio. Más información sobre la implementación de la configuración Subject Alternative Name (SAN) en un entorno de Active Directory puede encontrarse en el siguiente artículo de Microsoft:

[https://docs.microsoft.com/en-us/previous-versions/windows/it-pro/windows-server-2008-R2-and-2008/ff625722(v=ws.10)]()

{==OPTION ESC3==} Restringir qué entidades principales pueden actuar como agentes de inscripción y para qué usuarios o plantillas dichos agentes pueden inscribirse en su nombre. Esto puede configurarse en cada autoridad de certificación a través del complemento MMC de la Autoridad de Certificación (certsrv.msc) haciendo clic derecho en la CA -> Propiedades -> Agentes de Inscripción. Los detalles sobre la configuración de agentes de inscripción se encuentran en la siguiente URL:

[https://learn.microsoft.com/en-us/archive/technet-wiki/10942.ad-cs-security-guidance#Establish_Restricted_Enrollment_Agents]()

{==OPTION ESC7==} Eliminar los permisos "Emitir y Gestionar Certificados" y "Gestionar CA" del grupo/usuario {==XREF_VULN_GROUP/USER==}. {==CLIENTNAME==} debe restringir estos permisos a grupos administrativos apropiados.

{==OPTION ESC6/ESC3/ESC7==} Asegurarse de que las recomendaciones anteriores se apliquen en cada autoridad de certificación dentro de la red interna de {==CLIENTNAME==}.

{==OPTION ESC1/ESC2/ESC3/ESC4/ESC5==} Para cada autoridad de certificación, revisar las plantillas de certificado publicadas con el fin de prevenir la escalada de privilegios de administrador de dominio. Es posible enumerar las plantillas publicadas en una autoridad de certificación a través del complemento MMC de la Autoridad de Certificación (certsrv.msc), expandiendo una CA, haciendo clic en "Plantillas de Certificado", haciendo clic derecho en "Plantillas de Certificado" y luego en "Gestionar" para aplicar las siguientes recomendaciones relevantes.

{==OPTION ESC1/ESC2/ESC3==} En la pestaña "Extensión", asegurarse de que las plantillas de certificado especifiquen el número mínimo de Extended Key Usages (EKUs) necesarios para funcionar. Los siguientes EKUs permiten autenticación de dominio u otorgan permisos excesivos, por lo que {==CLIENTNAME==} debe asegurarse de que estén habilitados solo si es estrictamente necesario:

- Client Authentication (1.3.6.1.5.5.7.3.2)
- PKINIT Client Authentication (1.3.6.1.5.2.3.4)
- Smart Card Logon (1.3.6.1.4.1.311.20.2.2)
- Any Purpose (2.5.29.37.0)
- SubCA (sin EKUs)

{==OPTION ESC1==} En la pestaña "Subject Name", deshabilitar la configuración "Supply in Request" para las plantillas afectadas, con el fin de evitar que los solicitantes controlen el nombre del sujeto de un certificado. Si esta configuración que permite la suplantación de usuarios del dominio no puede eliminarse, aplicar la aprobación del certificado en la plantilla habilitando la configuración "CA certificate manager approval" en la pestaña "Issuance Requirements".

{==OPTION ESC1/ESC2/ESC3==} En la pestaña "Security", restringir los usuarios y grupos que tienen permiso de "Enroll" en las plantillas afectadas. {==OPTION==} Eliminar este permiso del grupo "Authenticated User" evitará que usuarios de dominio arbitrarios soliciten un certificado a través de esta plantilla.

{==OPTION ESC4==} En la pestaña "Security", revisar y eliminar permisos excesivos en las plantillas de certificado afectadas. {==OPTION==} El grupo "{==XREF_GROUP==}" debe {==tener únicamente permisos de "Read" y/o "Enroll"==} sobre una plantilla de certificado.

{==OPTION ESC5==} Eliminar los permisos "{==XREF_VULNERABLE_PERMISSION==}" para el grupo/usuario {=="XREF_GROUP/USER"==} sobre la cuenta de equipo/objeto/contenedores {=="XREF_PKI_OBJECT"==}.

{==OPTION ESC8==} Eliminar los endpoints HTTP de AD CS en la autoridad de certificación afectada si no son necesarios. De lo contrario, aplicar HTTPS y restringir la autenticación NTLM. Si deshabilitar NTLM no es viable, aplicar HTTPS y habilitar Extended Protection for Authentication. Más detalles se encuentran en el siguiente artículo:

[https://support.microsoft.com/en-gb/topic/kb5005413-mitigating-ntlm-relay-attacks-on-active-directory-certificate-services-ad-cs-3612b773-4043-4aa9-b23d-b87910cd3429]()

{==OPTION ESC11==} Eliminar los endpoints RPC de AD CS en la autoridad de certificación afectada si no son necesarios. De lo contrario, aplicar la firma SMB y restringir la autenticación NTLM.

Además, aplicar cifrado configurando el flag IF_ENFORCEENCRYPTICERTREQUEST con los siguientes comandos:

```
certutil -setreg CA\InterfaceFlags +IF_ENFORCEENCRYPTICERTREQUEST
net stop certsvc & net start certsvc
```

Más detalles se encuentran en el siguiente artículo:

[https://learn.microsoft.com/en-us/defender-for-identity/security-assessment-enforce-encryption-rpc]()

{==OPTION ANY ESC==} Por último, una guía completa sobre cómo implementar las recomendaciones anteriores puede encontrarse en la siguiente URL:

[https://www.specterops.io/assets/resources/Certified_Pre-Owned.pdf#page=100]()
