---
category: "PWD"
cvss: "7.2"
---
### Datos de Autenticación Sensibles Almacenados en Repositorios y Logic Apps
Se observó que varios Logic Apps revisados tenían datos de autenticación sensibles, como IDs de cliente y secretos de Azure, almacenados en texto claro en el código de la Logic App, como se muestra en los siguientes ejemplos:

{==LogicAppName==}

```MASKED SENSITIVE DATA```
#### Impacto: Alto
Un atacante que obtenga acceso a las credenciales, como {==corporate credentials, API keys and tenant secrets will be able to authenticate to systems using those credentials==}. Esto potencialmente le otorgará permisos para acceder y modificar los datos de {==CLIENTNAME==}.
#### Probabilidad: Bajo
Las claves de API y los secretos del tenant serán accesibles para operadores no autorizados del portal de Azure; sin embargo, un atacante necesitaría tener una cuenta válida de Azure para acceder a las claves en el código de la Logic App.
#### Recomendación
Se recomienda no almacenar valores secretos como parte del código. Considerar el uso de una identidad administrada y Key Vault para permitir que las Logic Apps recuperen secretos con políticas de acceso seguras y reglas de firewall de Key Vault. Además, asegurarse de que los secretos estén ocultos en el Historial de Ejecuciones mediante la configuración de Entrada Segura/Salida Segura disponible para las Acciones y Desencadenadores de Logic Apps.

Para más información, consulte la siguiente URL:

[https://learn.microsoft.com/en-us/azure/logic-apps/logic-apps-securing-a-logic-app?tabs=azure-portal]()
