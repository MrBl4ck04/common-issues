---
category: "APP-CNF"
cvss: "N/A"
report_on_external_network_test: true
---
### Sitios de Desarrollo y Pruebas Accesibles Públicamente
{Un sitio web||Sitios web} de prueba{s||} {fue||fueron} encontrado{s||} públicamente accesible{s||} a través de {la siguiente URL||las siguientes URLs}:

`{==URL del entorno de desarrollo/pruebas==}`
#### Impacto: Medio
Pueden existir vulnerabilidades explotables en el código que está en pruebas, lo que podría llevar a comprometer el sitio web y, potencialmente, cualquier otro sitio web o sistema en el mismo servidor. Los entornos de desarrollo también pueden contener datos de prueba sensibles o credenciales hardcodeadas.
#### Probabilidad: Bajo
Los servidores de pruebas son buscados por atacantes que buscan vulnerabilidades en aplicaciones, ya que típicamente están menos protegidos y menos rigurosamente probados para detectar vulnerabilidades de seguridad que los entornos de producción.
#### Recomendación
Considerar restringir el acceso al sitio web de pruebas a fuentes confiables, aplicando restricciones de direcciones IP y mecanismos de autenticación. Los entornos de desarrollo y pruebas no deben ser accesibles desde internet. Revisar los procesos de control de cambios para asegurar que los entornos de prueba se mantengan correctamente aislados de la red pública.
