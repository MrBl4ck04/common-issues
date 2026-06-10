---
category: "CNF"
cvss: "4.3"
---
### Protocolo Remoto del Sistema de Impresión Habilitado
Se encontró que el Protocolo Remoto del Sistema de Impresión (MS-RPRN) estaba habilitado en los hosts mencionados anteriormente, {==including critical servers such as domain controllers==}.

El protocolo MS-RPRN se utiliza para gestionar la comunicación relacionada con la impresión, como los trabajos de impresión. Un atacante con acceso a una cuenta de usuario de dominio con bajos privilegios puede explotar esto mediante la creación de una solicitud RPC para pedir al servidor que proporcione una actualización sobre los trabajos de impresión y envíe los resultados como notificación a un sistema arbitrario. La notificación provocaría que el servidor afectado que ejecuta el protocolo de impresión se autentique en el sistema controlado por el atacante utilizando autenticación NTLM. El atacante puede entonces redirigir esta autenticación hacia otro sistema donde la cuenta de equipo del servidor afectado tenga privilegios administrativos.

Un atacante puede utilizar el siguiente script para aprovechar el protocolo MS-RPRN y forzar al servidor vulnerable {==XREF_HOST==} a autenticarse en una máquina bajo su control en {==XREF_KALI_IP==}

{==AddPOC with printerbug.py or PrintSpooler==}

Una vez que la llamada RPC activa la notificación, el desafío-respuesta puede ser capturado en el sistema del atacante utilizando una herramienta como {==Responder/SMBserver==}, como se muestra a continuación:

{==XREF_captured_hash==}

{==OPTION==}Tenga en cuenta que esto puede ser aprovechado para comprometer el dominio de Active Directory, como se analiza en la sección {==XREF_exploitation_path==}.


{==OPTION PrinterNightmare==}
Además, se han descubierto {==recently==} una serie de vulnerabilidades críticas en el servicio Print Spooler (CVE-2021-1675, CVE-2021-34527 y CVE-2021-34481). Entre ellas, la conocida vulnerabilidad PrintNightmare (CVE-2021-34527) aprovecha el hecho de que el servicio Print Spooler no restringe el acceso a RpcAsyncAddPrinterDriver(), una función para instalar controladores de impresora de forma remota en un sistema Windows, para ejecutar código arbitrario con privilegios de SYSTEM en los sistemas afectados.

Durante las pruebas, se observó que los siguientes hosts eran vulnerables a la vulnerabilidad PrintNightmare.{==OPTION NO EXPLOITATION==} Tenga en cuenta que los exploits remotos contra el servicio Print Spooler pueden ocasionar en raras circunstancias que los sistemas afectados dejen de responder. Por este motivo, no se intentó explotar esta vulnerabilidad.
#### Impacto: Medio
{==OPTION_PRINTNIGHTMARE== raise impact} Un atacante podría explotar este problema para ejecutar comandos de forma remota o escalar sus privilegios en los objetivos afectados. Además, podría aprovechar esta vulnerabilidad para forzar la autenticación desde el host afectado hacia una máquina bajo su control y redirigir dicha autenticación hacia otros sistemas en la red de {==CLIENTNAME==}. Esto podría resultar en el compromiso de sistemas críticos de la organización.
#### Probabilidad: Medio
Para explotar este problema, un atacante requiere credenciales de dominio normales con bajos privilegios y que el protocolo MS-RPRN esté habilitado en los sistemas de {==CLIENTNAME==}. Existen herramientas públicas para explotar este problema; sin embargo, un atacante solo puede aprovechar esta vulnerabilidad en conjunto con otras vulnerabilidades en otros sistemas de la red de {==CLIENTNAME==}.
#### Recomendación
Se recomienda deshabilitar el servicio de cola de impresión si no es necesario. Si el servicio es requerido, asegurarse de que las cuentas de equipo donde se ejecuta el servicio no sean miembros de ningún grupo con privilegios. {==OPTION_PRINTNIGHTMARE==}Además, asegurarse de que se apliquen los parches necesarios para prevenir la explotación de la vulnerabilidad PrintNightmare.

Tenga en cuenta que deben considerarse aspectos adicionales antes de deshabilitar este servicio en los controladores de dominio. En un controlador de dominio, se añade un hilo al servicio responsable de eliminar objetos de cola de impresión obsoletos de Active Directory. Para que la depuración de impresión se realice automáticamente, el servicio de cola de impresión debe estar en ejecución en al menos un controlador de dominio en cada sitio. Si el servicio se deshabilita en todos los controladores de dominio, se recomienda implementar un medio alternativo para gestionar los objetos de cola de impresión obsoletos.

Para obtener más información, consultar las siguientes URLs:

[https://learn.microsoft.com/en-us/windows-server/security/windows-services/security-guidelines-for-disabling-system-services-in-windows-server#print-spooler]()
[https://learn.microsoft.com/en-us/defender-for-identity/security-assessment-print-spooler]()
[https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/how-to-configure-protected-accounts#BKMK_ProvidePUdcProtections]()
