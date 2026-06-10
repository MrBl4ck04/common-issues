---
category: "CNF"
cvss: "6.3"
---
### Rutas de Ejecutables de Servicio sin Comillas
El sistema{s||} afectado{s||} {fue||fueron} identificado{s||} como usuario de las rutas de ejecutables de servicio sin comillas indicadas. Una ruta de servicio sin comillas podría ser explotada por un atacante para escalar privilegios. Para que este ataque funcione, el sistema debe estar ejecutando un servicio con mayores privilegios que los del atacante, y que sea iniciado mediante una ruta que contenga espacios y no esté entre comillas.

```
PATHTOEXE
```

Cuando una ruta de servicio con espacios no está entre comillas, Windows la interpreta como cualquiera de las variaciones posibles de dicha ruta, dividiéndola en los espacios y comenzando desde la raíz del sistema de archivos. Esto significa que cuando Windows encuentra una ruta sin comillas como la siguiente:

```
C:\Program Files (x86)\Company Name\Service Name.exe
```

Windows intentará ejecutar un servicio en las siguientes ubicaciones, en el orden indicado:

```
C:\Program.exe
C:\Program Files.exe
C:\Program Files (x86)\Company.exe
C:\Program Files (x86)\Company Name\Service.exe
C:\Program Files (x86)\Company Name\Service Name.exe
```

Un atacante con los permisos adecuados podría colocar un ejecutable malicioso (payload) en cualquiera de estas ubicaciones antes de la ruta del servicio legítimo. Cuando Windows intente iniciar el servicio legítimo, el ejecutable malicioso se ejecutará en el contexto de la cuenta del servicio legítimo.
#### Impacto: Medio
Un atacante podría intentar escalar privilegios ejecutando un payload dentro del contexto del servicio original. Esto podría resultar en el control total del sistema afectado.
#### Probabilidad: Bajo
Para explotar este problema, un atacante primero necesitaría identificar un servicio con una ruta de ejecutable sin comillas que se inicie en el contexto de una cuenta con mayores privilegios. El atacante también necesitaría permisos para colocar un ejecutable malicioso en una ubicación que sea iniciada en lugar del servicio legítimo, y tendría que esperar a que el servicio se reinicie (por ejemplo, durante un reinicio del sistema), o provocar forzosamente el reinicio del servicio legítimo. Nótese que existen scripts automatizados disponibles públicamente para identificar y explotar este problema.
#### Recomendación
Se recomienda revisar la configuración de las rutas de ejecutables de servicio listadas anteriormente, y cualquier otra donde los nombres de ruta contengan espacios, asegurando que las rutas estén delimitadas con comillas dobles al inicio y al final de la cadena de ruta, indicando a Windows que la cadena debe tratarse como una única ruta. {==OPTION==} Esto puede requerir coordinación con los proveedores del software.
