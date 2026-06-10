---
category: "PRV"
cvss: "3.7"
---
### Service Buses de Azure Disponibles de Forma Anónima
Los Service Buses de Azure indicados a continuación parecen permitir acceso anónimo y devuelven mensajes de error detallados en respuesta a las solicitudes.

{==SERVERS==}

Cuando se envía una solicitud POST con JSON no válido, se devuelve un mensaje de error, como se muestra a continuación:

```
{"body":{"status":"700","errors":[{"code":"700","message":"There was a failure executing the receive pipeline: [...] Reason: Invalid property identifier character: {. Path '', line 1, position 1. "}]}}
```

Si se envía un JSON válido, se devuelve un error diferente, lo que implica que el servicio intenta analizar el mensaje sin verificar primero la presencia de un encabezado de autenticación apropiado:

{==URL==}
```
{"body":{"status":"700","errors":[{"code":"700","message":"There was a failure executing the receive pipeline: [...] Reason: Object reference not set to an instance of an object. "}]}}
```
#### Impacto: Medio
Un usuario anónimo podría ser capaz de enviar o recibir mensajes del Service Bus, lo que podría permitirle acceder a datos sensibles o inyectar mensajes maliciosos en otras aplicaciones.
#### Probabilidad: Bajo
Un atacante necesitaría identificar la URL del Service Bus y también conocer la estructura del JSON requerido para comunicarse con el Service Bus.
#### Recomendación
Se recomienda revisar todos los Service Buses de Azure y, si el acceso anónimo no es necesario, restringirlo. Donde se requiera acceso, asegúrese de que esté basado en el principio de mínimo privilegio, con acceso otorgado a los recursos únicamente cuando sea estrictamente necesario. Consulte el siguiente artículo de Microsoft para obtener más información:

[https://docs.microsoft.com/en-us/azure/service-bus-messaging/service-bus-messaging-security-controls]()
