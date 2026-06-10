---
category: "ATH"
cvss: "2.3"
---
### Contraseñas de Dominio Almacenadas con Algoritmo de Hash LM
El dominio de Active Directory {==DOMAIN==} almacena las contraseñas de las siguientes cuentas de usuario utilizando el algoritmo de hash LM.

{==ACCOUNTS==}

Existen varias debilidades conocidas en este algoritmo de hash que facilitan considerablemente la obtención de contraseñas a partir de un hash específico. Además, aproximadamente el 99,99 % del espacio de claves LM completo ha sido mapeado, lo que hace que el criptoanálisis mediante tablas rainbow sea sencillo.

{==OPTION==} Cabe señalar que los controladores de dominio han sido configurados para no almacenar hashes LM en las nuevas contraseñas; sin embargo, los hashes LM existentes no se eliminarán hasta que las contraseñas de esas cuentas sean cambiadas.
#### Impacto: Medio
Un usuario con nivel de Administrador de Dominio o un atacante con acceso a los hashes LM podría obtener rápidamente las contraseñas en texto claro. Posteriormente, podría intentar reutilizar estas contraseñas en otras cuentas o sistemas (véase la sección {==XREFPasswordReuse==}), o utilizarlas como punto de partida para descifrar contraseñas almacenadas en el formato más seguro NTLM.
#### Probabilidad: Bajo
Un atacante primero necesitaría haber obtenido acceso a nivel de Administrador de Dominio o acceso a nivel de SYSTEM en un Controlador de Dominio para obtener estos hashes, o haberlos recuperado de una copia de seguridad robada o mediante acceso físico al sistema.
#### Recomendación
Se recomienda asegurarse de que la configuración de seguridad "Seguridad de red: No almacenar el valor de hash de LAN Manager en el próximo cambio de contraseña" esté habilitada en el objeto de directiva de grupo "Directiva de dominio predeterminada". Se debe asegurar que todos los usuarios cambien sus contraseñas para eliminar los hashes LM de Active Directory tras habilitar esta configuración. El artículo a continuación ofrece más información.

[https://learn.microsoft.com/en-us/troubleshoot/windows-server/windows-security/prevent-windows-store-lm-hash-password]()

{==OPTION==} Cabe señalar que muchas de las cuentas con hashes LM se utilizan para ejecutar servicios, en lugar de ser cuentas de usuario regulares.
