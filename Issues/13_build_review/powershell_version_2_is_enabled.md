---
category: "CNF"
cvss: "N/A"
---
### PowerShell Versión 2 Habilitado
Se encontró que Windows PowerShell 2.0 estaba habilitado en el {==laptop==} inspeccionado. Las versiones más recientes, como Windows PowerShell 5.0, incorporan características avanzadas de registro que proporcionan detalles adicionales cuando se ejecuta malware en un sistema. Deshabilitar Windows PowerShell 2.0 mitiga un ataque de degradación que elude la característica de registro de bloques de script de Windows PowerShell 5.0.

{==SCREENSHOT==}
#### Impacto: Medio
Un atacante podría realizar un ataque de degradación y evadir las características de registro de las versiones más recientes de PowerShell. Esto podría resultar en que actividades maliciosas ejecutadas en el sistema no queden registradas y dificulten su detección e investigación.
#### Probabilidad: Bajo
Una gran cantidad de técnicas recientes utilizan PowerShell para llevar a cabo actividades maliciosas. Sin embargo, para explotar este problema, un atacante necesitaría estar motivado y tener conocimiento del entorno de {==CLIENTNAME==}.
#### Recomendación
Se recomienda deshabilitar Windows PowerShell 2.0 asegurándose de que "Windows PowerShell 2.0" no esté habilitado en la opción "Activar o desactivar las características de Windows".
