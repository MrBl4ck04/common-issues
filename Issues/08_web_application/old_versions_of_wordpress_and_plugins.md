---
category: "UPD"
cvss: "{==TBC==}"
report_on_external_network_test: true
---
### Versiones Antiguas de WordPress y Plugins
Se encontró que el sitio web afectado{s||} ejecuta versiones desactualizadas de WordPress Core y plugins.

La versión de WordPress instalada es {==5.6.2==} (véase la sección {==XREF_WORDPRESS_VERSION_DISCLOSURE==}), mientras que la última versión disponible es {==6.4.2==}.

{=OPTION WordPress version CVEs==}
Esta versión de WordPress ha sido asociada con una serie de exploits conocidos que pueden dar lugar a {==explain the public exploits==}.

Además, se observó que los siguientes plugins de WordPress están desactualizados {==OPTION Plugins CVEs==}y presentan diversas vulnerabilidades:
{==Create table==}
{==Plugin | Installed Version | Latest Version | CVE(s)==}

Las vulnerabilidades que afectan a estos plugins están relacionadas con fallos de {==CHANGEME SQL injection and cross-site scripting==}, que podrían permitir a un atacante {==CHANGEME retrieve the content of the database or execute client site attacks against users and administrators==}. Para más información, consulte las siguientes URLs:
{==CVE URLs==}
#### Impacto: Alto
Un atacante podría potencialmente explotar estas vulnerabilidades para {==CHANGEME dump the website's database or carry out client-side attacks against website users, leading to reputational damage and financial losses UPDATE IMPACT LEVEL APPROPRIATELY==}. El uso de versiones antiguas de software y plugins también podría resultar en la explotación de vulnerabilidades que estarían mitigadas en versiones más recientes.
#### Probabilidad: Medio
WordPress es un objetivo popular para los atacantes y con frecuencia se identifican nuevas vulnerabilidades en versiones antiguas del software.{== Aunque las vulnerabilidades tanto de WordPress como de sus plugins están documentadas, requieren ciertas configuraciones para poder ser explotadas.==}
#### Recomendación
Se recomienda actualizar a la última versión segura de WordPress Core. Debe existir un proceso para revisar y actualizar periódicamente los plugins instalados. Se recomienda considerar la configuración de actualizaciones automáticas para los plugins. Consulte la siguiente URL para más información sobre cómo actualizar una instalación de WordPress existente:

[https://wordpress.org/support/article/updating-wordpress]()
