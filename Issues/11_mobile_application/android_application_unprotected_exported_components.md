---
category: "MOB-QAL"
cvss: "TBC"
---
### Componentes Exportados Sin Protección en la Aplicación Android
{==NOTA: Adaptar este problema según corresponda; dependiendo de lo que se pueda hacer, el riesgo puede ir de informativo a alto. También cabe señalar que los componentes deben estar expuestos explícitamente; de lo contrario, solo el root puede interactuar con ellos==}

La aplicación Android {==AppName==} define una serie de componentes, como {==OPTION: Activities, Content Providers, Broadcast Receivers, Services==}, que no están protegidos. Esto significa que un atacante, o una aplicación maliciosa, puede interactuar con estos componentes. Los componentes afectados se enumeran a continuación{==, y a continuación se incluye una prueba de concepto==}.

{==CODIFY components in sections. Give a proof of concept of what an attacker could do==}
#### Impacto: Medio
Un atacante que pueda interactuar con {==este componente || estos componentes==} podría {==abusar de esto para facilitar varios ataques, como eludir los controles de la aplicación, contra la aplicación o contra otros usuarios==}.
#### Probabilidad: Medio
Es sencillo para un atacante identificar componentes de aplicación sin protección inspeccionando manualmente el archivo de manifiesto ("AndroidManifest.xml") o utilizando herramientas automatizadas.
#### Recomendación
Se recomienda garantizar que la aplicación reduzca sus componentes exportados a lo esencial, exportando, por ejemplo, únicamente la actividad principal. Este nivel de exposición puede lograrse en la mayoría de los casos a menos que la aplicación deba ofrecer integración con otras aplicaciones móviles.

{==OPTION==} Si esto no es posible, se recomienda definir elementos de permiso configurando el atributo "android:protectionLevel" en "signature" o "signatureOrSystem". Asignar estos permisos a los componentes definidos utilizando el atributo "android:permission". Los siguientes artículos proporcionan más información:

[https://developer.android.com/guide/topics/manifest/activity-element]()
{==Find Links related to the components==}

Cabe señalar que el usuario root {==(ver sección XREF-Root-Detection)==} seguirá siendo capaz de interactuar con los componentes protegidos de la aplicación.
