---
category: "MOB-PLF"
cvss: "2.9"
---
### Aplicación Android Permite Copias de Seguridad
Un usuario con acceso físico al dispositivo donde está instalada la aplicación Android puede crear una copia de seguridad del directorio de datos privados de la aplicación, lo que incluye los archivos de la aplicación{==, tales como bases de datos y preferencias compartidas==}.

Esto puede realizarse utilizando la función de copia de seguridad de Android Debug Bridge (ADB). La base de datos puede descargarse posteriormente para su procesamiento sin conexión, como se muestra a continuación:

{==SCREENSHOT==}
#### Impacto: Medio
Un atacante que obtenga acceso a los {==archivos sensibles de la aplicación, como XREF==} podría leer datos sensibles, como {==credenciales y datos personales del usuario==}.
#### Probabilidad: Bajo
Un atacante necesitaría tener acceso físico al dispositivo, poder desbloquearlo y conectarse a él mediante ADB. Esto también podría depender de otros factores, como que el dispositivo tenga habilitada la depuración USB de Android.
#### Recomendación
Se recomienda deshabilitar las copias de seguridad a través de ADB. Esto puede hacerse configurando el atributo "android:allowBackup" en "false" en el archivo de manifiesto de la aplicación ("AndroidManifest.xml").

Cabe señalar que este atributo está configurado como "true" por defecto y debe establecerse explícitamente en "false" para evitar las copias de seguridad.

También se debe tener en cuenta que un atacante suficientemente motivado con acceso físico al dispositivo víctima podría rootear el dispositivo y obtener acceso al directorio de datos privados de cualquier aplicación.
