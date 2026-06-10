---
category: "MOB-PLF"
cvss: "N/A"
---
### Depuración Habilitada en la Aplicación Android
La aplicación Android permite la depuración a través de una conexión con Android Debug Bridge (ADB), como se especifica en su archivo de manifiesto:

AndroidManifest.xml
{==XREF_CodifySnipper==}

Esto permitiría a un atacante inspeccionar el código de la aplicación y avanzar paso a paso durante su ejecución de manera controlada.

{==OPTION==} Cabe señalar que esto probablemente esté habilitado debido a que la aplicación se encuentra en desarrollo.
#### Impacto: Bajo
Aunque durante las pruebas no se expuso información obviamente sensible como resultado de este comportamiento, la depuración de una aplicación móvil puede llevar a que los atacantes evadan las restricciones de seguridad o fuercen a la aplicación a comportarse de cierta manera para la que no fue diseñada.
#### Probabilidad: Medio
Esta configuración es sencilla de identificar inspeccionando el archivo de manifiesto de la aplicación ("AndroidManifest.xml") o utilizando herramientas de evaluación de seguridad de Android disponibles libremente.
#### Recomendación
Se recomienda deshabilitar la depuración de la aplicación como se describe en el siguiente artículo:

[https://developer.android.com/studio/publish/preparing]()

Garantizar que todas las aplicaciones en producción tengan deshabilitados los mecanismos de depuración antes de ser publicadas.
