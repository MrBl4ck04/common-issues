---
category: "AD"
cvss: "6.9"
---
### Pass The Hash (PTH)
La vulnerabilidad Pass-The-Hash existe cuando un atacante puede obtener y utilizar los hashes criptográficos (valores representativos de una contraseña obtenidos mediante una función matemática, prácticamente imposibles de invertir) para autenticarse ante un servicio sin conocer la contraseña en texto claro. En Windows, muchos tipos de inicio de sesión generan y almacenan hashes, incluyendo: interactivos, de memoria caché, de servicio, de desbloqueo y accesos remotos interactivos.

A partir de la obtención de los archivos SAM y SYSTEM del equipo evaluado (cuya unidad de disco no estaba cifrada), se logró extraer los hashes de las cuentas de usuarios locales. Con el hash del administrador local (NTLMv1) se logró acceder de forma remota a múltiples equipos de la red utilizando la técnica Pass-The-Hash.

{==Lista de equipos comprometidos mediante PTH==}
#### Impacto: Alto
Un ataque Pass-The-Hash exitoso puede derivar en exfiltración de datos sensibles, alteración de información crítica y denegación de servicio mediante movimiento lateral. Además, permite al atacante persistir en la red y moverse hacia controladores de dominio o servicios críticos, potencialmente causando un compromiso organizacional amplio.
#### Probabilidad: Medio
Un atacante que obtenga credenciales de un usuario de altos privilegios podría extraer de forma remota los hashes de otros usuarios y realizar movimiento lateral dentro de la red interna.
#### Recomendación
Dado que esta falla depende del protocolo de autenticación NTLM de Microsoft y no existe una solución definitiva, se recomienda aplicar las siguientes medidas de mitigación:

- Implementar LAPS (Local Administrator Password Solution) de Microsoft para todas las cuentas de administración local.
- Utilizar medios no interactivos para administrar los equipos, evitando el uso de Remote Desktop para tareas administrativas rutinarias.
- Minimizar el número de administradores de dominio.
- Cambiar las contraseñas de los administradores con mayor frecuencia y no reutilizarlas.
- Utilizar las versiones más recientes de los sistemas operativos, que incluyen defensas adicionales contra PTH.
- Usar cuentas de administrador únicamente desde equipos de alta confianza, preferentemente sin acceso a internet.
- Deshabilitar el inicio de sesión remoto de usuarios locales en servicios NetBIOS y escritorio remoto para impedir el movimiento lateral inicial.
- Implementar cifrado de disco completo en todos los equipos para prevenir la extracción de archivos SAM y SYSTEM.
