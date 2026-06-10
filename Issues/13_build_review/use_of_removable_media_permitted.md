---
category: "MAL"
cvss: "3.2"
---
### Uso de Medios Extraíbles Permitido
{==OPTION==} Aunque se observaron algunas restricciones para evitar el uso de memorias USB, fue posible utilizar un dispositivo alternativo, como un teléfono móvil, para transferir datos del sistema{s||}. {==OR==} {==OPTION==} No existen restricciones en el sistema{s||} inspeccionado para evitar el uso de medios extraíbles, como {==USB sticks or mobile phones==}.
#### Impacto: Medio
Un atacante podría utilizar medios extraíbles para robar datos sensibles o introducir malware en la red interna. Esto podría resultar en una brecha de seguridad significativa, ya sea mediante la exfiltración de información confidencial o la infección del entorno con software malicioso.
#### Probabilidad: Medio
Varios incidentes de alto perfil recientes de compromiso de redes y datos se han producido como resultado del uso no controlado de medios extraíbles.
#### Recomendación
Se recomienda considerar restringir el acceso a medios extraíbles. Esto puede realizarse de varias formas según el grado de restricción requerido, incluyendo la deshabilitación física de los puertos de medios extraíbles o la aplicación de controles de software. Algunas configuraciones de BIOS del sistema permiten deshabilitar los puertos USB mediante una opción del BIOS. Tenga en cuenta que muchos teléfonos modernos se presentan a Windows como dispositivos Media Transfer Protocol (MTP) o Picture Transfer Protocol (PTP), en lugar de dispositivos de almacenamiento masivo, por lo que es posible que algunos métodos no los bloqueen.
