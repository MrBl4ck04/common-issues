---
category: "CNF"
cvss: "N/A"
---
### Los Servicios No Utilizan Chroot Jails
El {services below do|SERVICENAME service does} no utiliza chroot jails para aislar los procesos del resto del sistema operativo. Los chroot jails proporcionan a los procesos que se ejecutan en su interior una vista limitada del sistema de archivos, de modo que solo se pueda acceder a los archivos específicamente requeridos por el proceso. Esto proporciona una capa adicional de seguridad que un atacante debe superar en caso de comprometer el servicio{s||}.

```
$ sudo ls -l /proc/$(pidof -s {==SERVICE==})/root
{==OUTPUT==}
```
#### Impacto: Medio
Un atacante que explote una vulnerabilidad en el servicio{s||} podría obtener acceso al sistema de archivos raíz del servidor. Esto podría resultar en el acceso a información sensible (véase la sección {==XREFCleartextPasswords==}) y en la escalada de privilegios.
#### Probabilidad: Bajo
Un atacante necesitaría explotar una vulnerabilidad en el software del servidor para aprovechar este problema. {==OPTION==} Además, se utiliza virtualización para proporcionar aislamiento entre los diferentes servicios de la red.
#### Recomendación
Se recomienda considerar ejecutar los servicios dentro de chroot jails. La siguiente documentación contiene más detalles sobre cómo configurar esto con {==SERVICENAME==}:

{==LINK==}
