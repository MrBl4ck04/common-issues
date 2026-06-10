---
category: "CNF"
cvss: "6.5"
---
### Ejecución Especulativa en Windows
Los hosts inspeccionados no utilizan la configuración de seguridad que podría protegerlos contra una categoría de ataques conocidos en Windows denominados "ataques de canal lateral de ejecución especulativa". Estos ataques apuntan al hardware de la CPU en lugar del sistema operativo Windows en sí mismo, y afectan a muchos procesadores modernos, incluyendo Intel, AMD, VIA y ARM.

Los hosts inspeccionados no están completamente protegidos contra esta vulnerabilidad debido a las siguientes configuraciones inseguras en las claves de registro:

{==XREF==}

{==OPTION==}Tenga en cuenta que este problema fue identificado mediante un escáner de vulnerabilidades automatizado y, debido a restricciones de tiempo, no fue confirmado mediante pruebas manuales.
#### Impacto: Medio
Un atacante podría explotar exitosamente esta vulnerabilidad para comprometer los hosts afectados, dependiendo del ataque y del vector de ataque utilizado. Esto podría resultar en el acceso no autorizado a información procesada por la CPU.
#### Probabilidad: Medio
Algunos ataques de ejecución especulativa han sido simplificados al punto de poder ser explotados mediante JavaScript en una página web. Podría ser necesario cierto grado de ingeniería social para lograr que un usuario ejecute un programa malicioso o visite un sitio web malicioso.
#### Recomendación
Las recomendaciones actuales de Microsoft para la configuración de las claves de registro relacionadas se describen en los siguientes artículos:

[https://support.microsoft.com/en-us/topic/kb4457951-windows-guidance-to-protect-against-speculative-execution-side-channel-vulnerabilities-ae9b7bcd-e8e9-7304-2c40-f047a0ab3385]()
[https://support.microsoft.com/en-us/topic/kb4073119-windows-client-guidance-for-it-pros-to-protect-against-silicon-based-microarchitectural-and-speculative-execution-side-channel-vulnerabilities-35820a8a-ae13-1299-88cc-357f104f5b11]()
