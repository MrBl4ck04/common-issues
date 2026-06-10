---
category: "UPD"
cvss: "7.5"
---
### OpenSSL Vulnerable a Divulgación Remota de Memoria
La versión de OpenSSL instalada en el sistema afectado{s||} {es||son} vulnerable a un problema de divulgación de memoria. Un atacante remoto no autenticado puede explotar este problema enviando un paquete malformado de la extensión Heartbeat, lo que resulta en una sobrelectura de búfer y la devolución de contenidos arbitrarios de la memoria en la respuesta. A continuación se muestra un ejemplo de la información devuelta:

python heartbleed.py {==IP==} -p {==PORT==}
```
{==OUTPUT EXAMPLE==}
```

{==OPTION IF COOKIE FOUND==} Tenga en cuenta que se encontró una cookie de sesión dentro del fragmento de memoria devuelto. Un atacante podría utilizarla para secuestrar la sesión del usuario original y así acceder al sitio web, aunque durante las pruebas se observó que la cookie de sesión ya no era válida.

Puede encontrarse información adicional sobre esta vulnerabilidad en las siguientes URLs:

[http://heartbleed.com]()
[https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2014-0160]()
#### Impacto: Alto
Un atacante puede leer el contenido de fragmentos de memoria del servidor. Esto resulta en la divulgación de información sensible, incluyendo, entre otros, {==contraseñas, identificadores de sesión y claves privadas SSL.==}
#### Probabilidad: Alto
Esta vulnerabilidad es ampliamente conocida y el código de exploit está disponible públicamente. Esta vulnerabilidad está siendo explotada activamente.

{==OPTION==} Dado que el sitio web{||s} {está||están} restringido por dirección IP a usuarios de confianza únicamente, un atacante primero necesitaría acceso al sitio web para intentar explotar esta vulnerabilidad.
#### Recomendación
Se recomienda resolver este problema actualizando OpenSSL a la última versión, o recompilando OpenSSL con la opción "-DOPENSSL_NO_HEARTBEATS".

{==OPTION IF NAS This will require a firmware update==}. {==DETAILS OF VENDORS FIRMWARE UPDATE STATUS.==}
