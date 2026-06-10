---
category: "CNF"
cvss: "N/A"
---
### SMB Versión 1 en Uso
Se encontró habilitado SMB versión 1 en el sistema afectado{s||}. SMBv1 es un protocolo antiguo y carece de las características de seguridad implementadas en versiones más recientes de SMB, como la integridad de preautenticación, la negociación de dialecto seguro, el cifrado, mejoras en las protecciones contra ataques de man-in-the-middle (MitM) y la firma de mensajes.

Puede encontrarse información adicional sobre los problemas de seguridad que afectan a SMBv1 en el siguiente artículo de Microsoft:

[https://techcommunity.microsoft.com/t5/storage-at-microsoft/stop-using-smb1/ba-p/425858]()

{==OPTION, IF KB4013389 is not installed==}Además, el {==laptop==} no tiene instalado el parche KB4013389. Este parche corrige una vulnerabilidad (CVE-2017-0144) que permite a un atacante ejecutar código remoto en un sistema objetivo (véase la sección {==XREF_MISSING_WINDOWS_UPDATES==}). El código de exploit, denominado ETERNALBLUE, está disponible públicamente y un gran número de sistemas se vieron afectados por esta vulnerabilidad y comprometidos por el malware WannaCry.
#### Impacto: Medio
El uso de SMBv1 introduce vulnerabilidades que están mitigadas en versiones más recientes. Un atacante podría aprovechar estas vulnerabilidades para realizar ataques de degradación, ataques MitM o ejecutar código remoto en el {==laptop==} (véase la sección {==XREF_MISSING_WINDOWS_UPDATES==}).
#### Probabilidad: Medio
SMBv1 está instalado y habilitado en la mayoría de las versiones de Windows. Además, los exploits que aprovechan las vulnerabilidades de SMBv1 están disponibles públicamente.
#### Recomendación
Se recomienda considerar la deshabilitación de SMBv1, de acuerdo con la recomendación de Microsoft detallada en el siguiente artículo.

[https://learn.microsoft.com/en-gb/windows-server/storage/file-server/troubleshoot/detect-enable-and-disable-smbv1-v2-v3]()

Tenga en cuenta que las versiones antiguas de Windows o algunas aplicaciones de terceros podrían no funcionar con versiones más recientes de SMB, como se detalla en el siguiente artículo:

[https://learn.microsoft.com/en-gb/archive/blogs/josebda/windows-server-2012-r2-which-version-of-the-smb-protocol-smb-1-0-smb-2-0-smb-2-1-smb-3-0-or-smb-3-02-are-you-using]()
