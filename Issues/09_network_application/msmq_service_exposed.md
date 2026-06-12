---
category: "NET-SVC"
cvss: "9.8"
report_on_external_network_test: true
---
### Servicio MSMQ Expuesto — CVE-2023-21554 (QueueJumper)
El servicio Microsoft Message Queuing (MSMQ) se encuentra accesible en el puerto TCP 1801 desde redes no confiables. Se identificó que el sistema afectado es vulnerable a CVE-2023-21554, conocida como "QueueJumper", una vulnerabilidad crítica de ejecución remota de código (RCE) en el componente de MSMQ de Windows. Un atacante podría enviar paquetes MSMQ especialmente construidos para ejecutar código arbitrario en el contexto del servicio de mensajería, sin necesidad de autenticación previa.

Sistemas afectados:
{==LISTOFSYSTEMS==}

{==PROOF OF CONCEPT - Include packet capture or PoC reference==}
#### Impacto: Crítico
Un atacante podría ejecutar código arbitrario de forma remota en el sistema afectado con los privilegios del servicio MSMQ, lo que típicamente permite comprometer completamente el servidor. Esto podría facilitar el movimiento lateral dentro de la red interna, acceso a datos sensibles y uso del sistema como punto de pivote para ataques adicionales.
#### Probabilidad: Alto
El parche para CVE-2023-21554 fue publicado por Microsoft en abril de 2023 (MS23-Apr). Exploits públicos de prueba de concepto están disponibles. La exposición del puerto 1801/TCP sin restricciones de firewall permite que cualquier atacante externo intente explotar la vulnerabilidad.
#### Recomendación
Se recomienda aplicar de forma inmediata las actualizaciones de seguridad de Microsoft correspondientes al boletín MS23-Apr o posterior. Si el servicio MSMQ no es necesario, deshabilitarlo mediante el Panel de Control → Características de Windows. En caso de ser requerido, restringir el acceso al puerto TCP 1801 únicamente a sistemas que necesiten comunicarse con el servicio mediante reglas de firewall.

Véase el siguiente artículo de Microsoft para más información:

[https://msrc.microsoft.com/update-guide/vulnerability/CVE-2023-21554]()
