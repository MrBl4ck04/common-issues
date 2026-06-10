---
category: "PRC"
cvss: "N/A"
---
### Monitoreo de Seguridad Insuficiente
Se observó que una gran cantidad de recomendaciones de seguridad están pendientes en el "Centro de Seguridad" del portal de Azure, lo que indica que no se realiza un seguimiento activo de estas. {==OPTION==} Tenga en cuenta que algunas de las recomendaciones son falsos positivos, ya que {==CLIENTNAME==} ha implementado controles compensatorios de una manera diferente a la propuesta por Microsoft.

{==XREF_SCREENSHOT==}
#### Impacto: Medio
Los recursos de Azure podrían no estar suficientemente protegidos.
#### Probabilidad: Bajo
Un atacante aún necesitaría comprometer uno de los recursos de Azure para que esto se convierta en un problema.
#### Recomendación
Se recomienda revisar e implementar periódicamente las recomendaciones de seguridad del "Centro de Seguridad" de Azure. Asegurarse de que las recomendaciones innecesarias sean descartadas del portal para mantener un monitoreo de seguridad efectivo. Más detalles pueden encontrarse en la siguiente URL:

[https://learn.microsoft.com/en-us/azure/defender-for-cloud/implement-security-recommendations]()
