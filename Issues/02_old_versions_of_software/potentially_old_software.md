---
category: "UPD"
cvss: "TBC"
---
### Software Potencialmente Desactualizado
El sistema afectado{s||} parece{||n} estar ejecutando varias versiones antiguas de software, las cuales se muestran a continuación.

| Software | Versión en Uso | Última Versión del Paquete {==Distribution==} |
| | | |

{==OPTION==} La información de versión revelada {==y los encabezados HTTP==} sugiere{==n==} que el servidor indicado ejecuta {==CentOS 6==}. Si el software listado anteriormente fue instalado mediante un gestor de paquetes, es posible que también se hayan instalado parches de seguridad retroportados, por lo que este problema podría ser un falso positivo.
#### Impacto: Medio
Un atacante podría explotar cualquier vulnerabilidad existente en las versiones antiguas del software indicado para comprometer el sistema. Las versiones antiguas del software no recibirán actualizaciones de seguridad para mitigar las vulnerabilidades recién descubiertas.
#### Probabilidad: Bajo
Si bien existen varias vulnerabilidades para estas versiones de software, requieren configuraciones específicas para ser explotables, o son complejas de explotar. Como se mencionó anteriormente, es probable que las versiones en ejecución tengan parches de seguridad aplicados.
#### Recomendación
Se recomienda verificar las versiones de los paquetes instalados y asegurarse de que coincidan con la última versión disponible. {==OPTION==} En CentOS, la versión del paquete instalado puede verificarse de la siguiente manera:

```
$ rpm -q <package name>
```

{==OPTION==} En Debian, la versión del paquete instalado puede verificarse de la siguiente manera:

```
$ apt-cache policy <package name>
```

Se recomienda garantizar que existan procedimientos para actualizar el software de manera oportuna cuando se encuentren disponibles nuevas versiones.
