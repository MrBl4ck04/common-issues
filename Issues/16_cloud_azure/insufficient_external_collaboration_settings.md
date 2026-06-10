---
category: "CNF"
cvss: "N/A"
---
### Configuración Insuficiente de Colaboración Externa
Una revisión de la configuración de colaboración externa en Azure Active Directory (AAD) reveló que {==anyone including guests==} puede agregar invitados al entorno 365 y acceder a recursos como SharePoint para colaborar en proyectos.{==OPTION==}Además, las invitaciones no están restringidas por dominio. Esta configuración puede verse a continuación:

{==SCREENSHOT==}
#### Impacto: Medio
El acceso externo a los recursos de 365 por parte de usuarios no verificados podría resultar en la divulgación de información sensible o en que un atacante obtenga información adicional sobre el entorno para llevar a cabo ataques posteriores.
#### Probabilidad: Bajo
Un atacante necesitaría persuadir a los usuarios de {==CLIENTNAME==} para que lo inviten al entorno 365 y así obtener acceso a estos recursos. Además, las cuentas de invitado tienen restricciones adicionales que limitan lo que pueden acceder.
#### Recomendación
Se recomienda revisar la configuración de colaboración externa y restringir la capacidad de los usuarios sin privilegios de administrador para agregar invitados al entorno, así como evitar que dichos invitados añadan otros usuarios. Para más información, consulte la siguiente URL:

[https://learn.microsoft.com/en-us/microsoft-365/solutions/microsoft-365-guest-settings?view=o365-worldwide]()
