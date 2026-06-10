---
category: "CNF"
cvss: "N/A"
---
### Configuración de Diagnóstico No Habilitada
Se encontró que una gran cantidad de recursos no tienen habilitada la configuración de diagnóstico, como se muestra en el siguiente ejemplo:

{==https://portal.azure.com/#view/Microsoft_Azure_Monitoring/AzureMonitoringBrowseBlade/~/diagnosticsLogs==}

{==SCREENSHOT==}
#### Impacto: Medio
En caso de ocurrir un incidente, una investigación podría verse obstaculizada por la insuficiente disponibilidad de registros sobre los recursos de Azure.
#### Probabilidad: Bajo
Para que este problema tenga un impacto en la organización, sería necesario que ocurra un incidente que requiera registros para su investigación.
#### Recomendación
Se recomienda revisar los recursos mencionados y asegurarse de que la configuración de diagnóstico refleje los requisitos de retención de registros de las políticas organizacionales. Garantizar que los recursos en producción tengan habilitada la configuración de diagnóstico.
