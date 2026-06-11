---
category: "PWD"
cvss: "5.1"
---
### Uso de Contraseñas por Defecto
Es posible acceder a {un panel de administración||servicios de red} utilizando credenciales por defecto conocidas. El uso de contraseñas por defecto dentro de la organización representa un riesgo, ya que estas credenciales son fácilmente conocidas o públicas, lo que facilita accesos no autorizados.

{==Descripción del servicio o dispositivo afectado y credenciales por defecto identificadas==}
#### Impacto: Alto
La posibilidad de acceder con credenciales por defecto permite modificar la configuración del servicio o dispositivo y, potencialmente, utilizarlo como punto de apoyo para realizar ataques más elaborados dentro de la red.
#### Probabilidad: Alto
Las credenciales por defecto son ampliamente conocidas y publicadas. Un atacante con acceso a la red podría autenticarse fácilmente y manipular la configuración sin mayores obstáculos.
#### Recomendación
- No utilizar contraseñas por defecto en ningún sistema, dispositivo o servicio.
- Modificar las contraseñas de todos los dispositivos y servicios que cuenten con credenciales por defecto, reemplazándolas por contraseñas robustas y únicas.
- Establecer un proceso de hardening para nuevos equipos que incluya el cambio obligatorio de credenciales antes de su incorporación a la red.
