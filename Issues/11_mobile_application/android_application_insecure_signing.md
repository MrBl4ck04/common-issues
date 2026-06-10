---
category: "MOB-PLF"
cvss: "N/A"
---
### Firma Insegura en la Aplicación Android
La aplicación Android está firmada utilizando el esquema de firma v1, lo que la hace vulnerable a la vulnerabilidad Janus (CVE-2017-13156) en versiones de Android de 5.1.1 a 8.0, inclusive, lo que permitiría a un atacante manipular el APK sin invalidar su firma. Es posible verificar el esquema de firma utilizando una herramienta como "apksigner", como se muestra a continuación:

apksigner verify -v {==appname.apk==}
{==CODEBLOCK==}
#### Impacto: Medio
Un atacante podría manipular el APK sin invalidar la firma, lo que le permitiría agregar código malicioso a la aplicación legítima {==APPNAME==}.
#### Probabilidad: Bajo
La víctima necesitaría instalar una versión maliciosa de la aplicación; por lo tanto, se requeriría un elemento de ingeniería social.
#### Recomendación
Se recomienda utilizar únicamente el esquema seguro v2, como se describe en el siguiente artículo:

[https://source.android.com/docs/security/features/apksigning/v2]()

Cabe señalar que esto impedirá que la aplicación se instale en versiones de Android anteriores a 7.0.

Para cambiar el algoritmo de firma, podría ser necesario modificar el nivel de API compatible con la aplicación. Por favor, consulte el siguiente artículo para obtener más información:

[https://developer.android.com/reference/java/security/Signature]()
