---
category: "MOB-ATZ"
cvss: "N/A"
---
### Permisos Potencialmente Inapropiados en la Aplicación Android
{==NOTA El nivel de riesgo depende del tipo y cantidad de permisos solicitados, ajustar según corresponda ==}
La aplicación Android {==AppName==} requiere una serie de permisos para su instalación, la mayoría de los cuales parecen ser necesarios. Sin embargo, los siguientes permisos podrían no ser obligatorios para que la aplicación funcione correctamente:

{==CODIFY Permissions==}
#### Impacto: Medio
Los permisos innecesarios podrían ampliar la superficie de ataque, y los usuarios de Android estarán menos dispuestos a confiar en la aplicación debido a los permisos adicionales requeridos.
#### Probabilidad: Bajo
Es poco probable que los usuarios dejen de usar la aplicación debido a este problema. Cabe señalar que estos permisos podrían ser necesarios y, por lo tanto, esto podría ser un falso positivo.
#### Recomendación
Se recomienda revisar la aplicación Android y modificar su archivo de manifiesto ("AndroidManifest.xml") para solicitar únicamente los permisos específicamente necesarios. Consulte el siguiente enlace para obtener más información:

[https://developer.android.com/privacy-and-security/security-tips#Permissions]()
