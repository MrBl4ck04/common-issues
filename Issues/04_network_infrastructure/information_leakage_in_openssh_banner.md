---
category: "CNF"
cvss: "5.3"
---
### Fuga de Información en el Banner de OpenSSH
El banner del servicio SSH disponible en el puerto 22 del sistema{s||} afectado{s||} muestra la distribución y versión principal del sistema operativo del host:

{==IP==}
```
{==SSH-2.0-OpenSSH_5.9p1 Debian-5ubuntu1==}
```
#### Impacto: Bajo
Se expone información innecesaria del sistema relacionada con la distribución del host.
#### Probabilidad: Medio
Esta información puede identificarse fácilmente enviando una solicitud de conexión SSH al servidor y examinando las cabeceras de la respuesta.
#### Recomendación
Se recomienda agregar las siguientes directivas al archivo de configuración "sshd_config":

```
DebianBanner no
```
