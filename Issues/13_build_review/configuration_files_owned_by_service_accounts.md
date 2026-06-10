---
category: "CNF"
cvss: "N/A"
---
### Archivos de Configuración Propiedad de Cuentas de Servicio
El archivo{s de configuración de los servicios a continuación son| de configuración del servicio SERVICENAME es} propiedad de la{s||} cuenta{s||} de servicio respectiva{s||}, como se muestra en el ejemplo{s||} a continuación:

```
$ ls -l /etc/{==CONFIGFILE==}
{==OUTPUT==}
```
#### Impacto: Medio
Si un atacante logra explotar una vulnerabilidad en {uno de estos servicios|este servicio}, podría modificar el archivo{s||} de configuración. Esto podría permitirle reconfigurar el servicio para deshabilitar otras funciones de seguridad o para facilitar la explotación de otros sistemas.
#### Probabilidad: Bajo
Un atacante necesitaría identificar y explotar una vulnerabilidad en {uno de estos servicios||este servicio} para aprovechar este problema.
#### Recomendación
Se recomienda asegurar que los archivos de configuración de los servicios sean propiedad de root y que la cuenta de usuario del servicio no tenga permisos de escritura sobre dichos archivos.
