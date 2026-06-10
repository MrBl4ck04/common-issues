---
category: "NET"
cvss: "4.4"
---
### Segregación Insuficiente de la Red Inalámbrica respecto a la LAN Interna
El escaneo de red desde los siguientes SSIDs de redes inalámbricas reveló que no existe segregación de red entre las redes inalámbricas y la red interna {==NAME==}.

```
{==LIST_OF_SSID==}
```

Cuando un cliente está conectado a través de cualquiera de estas redes inalámbricas, puede alcanzar el controlador de dominio en {==ADDRESS==}, que se encuentra en la red interna, como se muestra en los resultados del escaneo de puertos en el apéndice {==XREF==}. Por lo tanto, un atacante que comprometa un cliente conectado a cualquiera de estas redes inalámbricas obtendrá acceso sin restricciones a la red y los recursos de {==CLIENTNAME==}.
#### Impacto: Alto
Un atacante autenticado en las redes inalámbricas anteriores podría acceder a la red interna de {==NAME==}. Esto potencialmente permitiría al atacante realizar ataques adicionales y comprometer sistemas clave para obtener acceso a datos confidenciales.
#### Probabilidad: Medio
{==OPTION==} [si es red abierta, establecer probabilidad alta; si es wpa-2 con claves fuertes, establecer probabilidad baja]
Un atacante necesitaría obtener acceso a la red inalámbrica para llevar a cabo este ataque.
#### Recomendación
{==OPTION_IS_GUEST==} Esta es una red de invitados; por lo tanto, se recomienda deshabilitar cualquier acceso a la red interna.

{==OPTION_IS_STAFF==} Se recomienda revisar la configuración de las redes inalámbricas anteriores y realizar una evaluación de riesgos para determinar si el acceso a la red interna es necesario.

Si se requiere acceso interno, garantizar que existan controles de seguridad para prevenir el acceso no autorizado a la red inalámbrica. Por ejemplo, se recomienda migrar la red inalámbrica a WPA2-Enterprise o, alternativamente, requerir que todos los clientes inalámbricos establezcan una conexión VPN para acceder a los recursos de la red interna. Asegurar que existan políticas y procedimientos para deshabilitar las cuentas de empleados desvinculados y para realizar evaluaciones inalámbricas periódicas.
