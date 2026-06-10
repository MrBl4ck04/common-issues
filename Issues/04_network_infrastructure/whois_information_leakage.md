---
category: "CNF"
cvss: "5.8"
---
### Filtración de Información en Registros Whois
Los registros WHOIS para el{los dominios a continuación revelan||dominio DOMAINNAME revela} información de identificación personal, incluyendo {==detalles sobre el registrante==}. Esta información podría ser de utilidad para un atacante como parte de un ataque de ingeniería social o un ataque del lado del cliente.

{==DOMAINLIST==}

A continuación se muestra un ejemplo de la información disponible:

$ whois {==DOMAIN==}
```
{==WHOISDATA==}
```
#### Impacto: Bajo
Si bien no se expone información obviamente sensible, los datos sobre miembros del personal son frecuentemente recopilados por atacantes que se preparan para un ataque de ingeniería social. {==OPTION==} Estos datos exponen la convención de nomenclatura de correos electrónicos de la organización, lo que permite a un atacante derivar direcciones de correo a partir de nombres de empleados. Esto podría resultar en campañas de phishing dirigidas contra el personal.
#### Probabilidad: Medio
Esta información está disponible públicamente y requiere muy poco conocimiento técnico para obtenerla. Los registros WHOIS son una fuente de información habitual para los atacantes.
#### Recomendación
Se recomienda actualizar los datos de contacto WHOIS para eliminar esta información, a menos que exista un requisito comercial específico para que dicha información sea de acceso público. {==OPTION==} Cuando se requieran direcciones de correo electrónico, considere utilizar cuentas genéricas en lugar de correos personales. Alternativamente, considere el uso de servicios de protección de privacidad, como WhoisGuard, si es posible.
