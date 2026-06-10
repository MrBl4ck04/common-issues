---
category: "APP-CNF"
cvss: "5.3"
---
### El Servidor Web Expone la Dirección IP Interna
{Los servidores web||El servidor web} listados anteriormente exponen {su||su} dirección{es IP||} interna{s|| (INTERNALIP)}. Esta información puede ser útil para un atacante. Esta{s||} dirección{es IP||} puede{n||} exponerse enviando una única solicitud HTTP al servidor web utilizando una herramienta como curl:

curl --http1.0 -IH "Host:" {==URL==}
```
{==REPSONSE==}
```
#### Impacto: Bajo
Se expone información innecesaria del sistema que puede ser útil para un atacante que busca explotar vulnerabilidades adicionales, como la falsificación de solicitudes del lado del servidor. {==OPTION==} Nótese que el requisito 1.4.5 del estándar PCI DSS establece que las direcciones IP internas no deben ser divulgadas.
#### Probabilidad: Medio
Esta información está fácilmente disponible mediante escaneo automatizado o inspección manual.
#### Recomendación
{==OPTION IIS6==} Asegurarse de que KB834141 esté instalado y configurar el servidor para que responda con un nombre de host en lugar de su dirección IP interna, como se indica en el siguiente artículo de Microsoft:

[https://support.microsoft.com/en-us/help/834141]()

{==OPTION IIS7==} Asegurarse de que KB967342 esté instalado y configurar el servidor para que responda con un nombre de host en lugar de su dirección IP interna, estableciendo la opción de configuración "alternateHostName":

```
<system.webServer>
  <serverRuntime alternateHostName="{==HOSTNAME==}" />
</system.webServer>
```

{==OPTION Apache==} Asegurarse de que la directiva "ServerName" esté configurada con el nombre de host del sitio web en los archivos de configuración de Apache, para garantizar que la dirección IP interna no sea divulgada.
