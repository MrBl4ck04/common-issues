---
category: "NET"
cvss: "6.9"
---
### Ejecución de Código y Denegación de Servicio en RDP (CVE-2019-0708 / BlueKeep)
La vulnerabilidad CVE-2019-0708, conocida como BlueKeep, se encuentra en el Servicio de Escritorio Remoto (RDP). Un atacante puede enviar solicitudes especialmente diseñadas para ejecutar código arbitrario o causar una denegación de servicio en el sistema afectado. La explotación no requiere autenticación previa.

{==Evidencia de la verificación de vulnerabilidad sin realizar explotación activa==}

**Nota:** No se realizó la explotación completa de esta vulnerabilidad durante la evaluación ya que podría generar una denegación de servicio y causar daños al sistema afectado.
#### Impacto: Medio
Un atacante puede enviar una consulta malformada hacia el servicio RDP que permita la ejecución de código remoto en el equipo afectado o causar una denegación de servicio, comprometiendo la disponibilidad del sistema.
#### Probabilidad: Medio
Existen exploits públicos disponibles en internet para esta vulnerabilidad. Un atacante interno o con acceso al puerto RDP podría explotar esta falla sin grandes conocimientos técnicos.
#### Recomendación
Microsoft ha publicado parches de seguridad para esta vulnerabilidad. Se recomienda:

- Instalar el parche de seguridad correspondiente (KB4499175 y posteriores): [https://www.catalog.update.microsoft.com/Search.aspx?q=KB4499175]()
- En caso de no necesitar el servicio RDP, deshabilitarlo completamente.
- Si el servicio RDP es necesario, restringir el acceso mediante firewall a únicamente las IPs de confianza y habilitar la Autenticación a Nivel de Red (NLA).
- Mantener un proceso regular de gestión de parches para garantizar que los sistemas permanezcan actualizados.
