---
category: "UPD"
cvss: "9.8"
---
### Vulnerabilidad Shellshock en Variables de Entorno de Bash
El sistema{s||} afectado{s||} {ejecuta||ejecutan} una versión del entorno de línea de comandos Bash (Bourne-Shell) que es conocida por ser vulnerable a ataques de ejecución remota de código. Esta vulnerabilidad (referenciada como CVE-2014-6271 y CVE-2014-7169, y apodada "Shellshock") afecta a numerosas plataformas, incluyendo directamente las principales plataformas basadas en UNIX y Linux, y a varios otros sistemas de forma indirecta.

Esta vulnerabilidad está relacionada con la capacidad de ciertas aplicaciones y servicios, como Apache u OpenSSH, de definir arbitrariamente variables de entorno en Bash que especifican una definición de función sin escapar adecuadamente los parámetros relacionados. Las versiones vulnerables de Bash procesarán estas definiciones de función y luego continuarán procesando cualquier comando de shell que haya sido añadido como parámetro.

El siguiente ejemplo de prueba de concepto demuestra cómo se puede explotar esta vulnerabilidad a través del módulo "mod_cgi" de Apache, para mostrar el contenido del archivo local "shadow" en el servidor web:

```
https://www.example.com/cgi-bin/defaultpage.cgi?x='() { :;}; echo x' bash -c "cat /etc/shadow"#
root:$6$X*****X/:1:0:1:1:::
```

Para más información, consulte los siguientes enlaces:

[https://nvd.nist.gov/vuln/detail/CVE-2014-6271]()
[https://access.redhat.com/security/vulnerabilities/shellshock]()
#### Impacto: Alto
Es posible ejecutar comandos del sistema operativo con privilegios en el contexto del servicio afectado, en este caso {==el usuario local "apache"==}. Esto afecta la confidencialidad e integridad de cualquier información a la que tenga acceso dicho contexto, y además puede facilitar otros ataques destinados a comprometer el propio servidor u otra infraestructura interna.
#### Probabilidad: Alto
Esta vulnerabilidad es ampliamente publicada, se explota activamente y el código de exploit está disponible libremente. La prevalencia de Bash como entorno de línea de comandos en Linux, UNIX y otros sistemas operativos embebidos similares lo convierte en un objetivo muy buscado por los atacantes.
#### Recomendación
Se recomienda actualizar a la última versión de Bash con urgencia, y revisar las políticas y procedimientos de parcheo y actualización existentes para todos los sistemas, en particular aquellos expuestos a Internet, a fin de garantizar una respuesta rápida ante cualquier vulnerabilidad similar identificada en el futuro.

Cabe señalar que esta vulnerabilidad está relacionada con Bash en sí mismo, {==no con Apache==}, y entre los otros vectores de ataque reportados se incluyen OpenSSH y algunos servicios de cliente DHCP. Por lo tanto, se debe considerar si un entorno de línea de comandos alternativo podría ser más apropiado.

Se recomienda también asegurarse de que las cuentas de usuario no interactivas, {==como la cuenta "Apache" mencionada anteriormente==}, no tengan shells interactivos, como Bash, configurados. Esto puede hacerse en sistemas Linux especificando el siguiente parámetro al final de la línea correspondiente en el archivo "/etc/passwd":

```
/bin/false
```
