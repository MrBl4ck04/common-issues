---
category: "CNF"
cvss: "5.3"
---
### Servidor DNS Revela su Versión
{Los servidores DNS en las siguientes direcciones revelan su versión||El servidor DNS en ADDRESS revela su versión} en respuesta a consultas del registro de texto "version.bind" en la clase CHAOS.

{==HOSTS==}
#### Impacto: Bajo
La información de versión puede ser de utilidad para un atacante.
#### Probabilidad: Medio
Esto es sencillo de identificar realizando una consulta DNS de "version.bind".
#### Recomendación
{==OPTIONBind==} Establezca la directiva "version" en la sección "options" del archivo de configuración named.conf del servidor DNS.

{==OPTIONMicrosoft==} La utilidad de línea de comandos "dnscmd" puede usarse para deshabilitar las respuestas de consulta de versión en el DNS de Microsoft, como se muestra a continuación:

```
dnscmd /config /EnableVersionQuery 0
```

Se puede encontrar más información sobre "dnscmd" y las distintas propiedades de configuración en las siguientes URLs:

[https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-server-2012-R2-and-2012/cc772069(v=ws.11)]()
[https://msdn.microsoft.com/en-us/library/cc422472.aspx]()
