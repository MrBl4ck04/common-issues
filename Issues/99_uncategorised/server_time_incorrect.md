---
category: "CNF"
cvss: "5.3"
---
### Hora del Servidor Incorrecta
Se encontró que el servidor{es listados a continuación tenían|| en HOSTNAME tenía} una hora incorrecta configurada, {como se muestra a continuación||y estaba XX minutos LENTO/RÁPIDO}. La hora del servidor se comparó con un servidor sincronizado con el servicio de hora NTP "pool.ntp.org". Las marcas de tiempo se obtuvieron de {==the HTTP headers sent by the server.==}

```
{==PROOF==}
```
#### Impacto: Medio
Una hora incorrecta en un sistema afecta la validez de los registros de auditoría. Esto tiene impacto en la responsabilidad de las acciones realizadas en el servidor y dificulta la correlación de actividades y archivos de registro entre múltiples sistemas. Esto puede tener un efecto en cualquier investigación forense o legal.
#### Probabilidad: Medio
Varias investigaciones forenses de alto perfil se han visto comprometidas como resultado de una sincronización de tiempo inconsistente.
#### Recomendación
Se recomienda asegurarse de que la hora del servidor esté sincronizada con tres o más servidores de tiempo de confianza mediante NTP. Idealmente, las fuentes de tiempo primarias deben ser de Estrato 3 o superior. Consulte la siguiente URL para más detalles:

[https://www.ntppool.org/en/]()

{==OPTION_YEARS_OUT_LINUX==}Tenga en cuenta que algunos programas NTP pueden negarse a corregir un sistema si la hora obtenida difiere significativamente, por ejemplo, en varios años. Por este motivo, puede ser necesario establecer primero manualmente la hora del sistema aproximada. El siguiente comando es un ejemplo de cómo establecer manualmente la fecha y hora en un sistema basado en Linux desde la línea de comandos:

```
date -s "29 MAY 2018 13:30:00"
```
