---
category: "{==APP-DAT/NET==}"
cvss: "6.5"
---
### Tráfico SQL Server Sin Cifrar
El {==FIXME thick client==} se conecta directamente a los servidores SQL{||} listados anteriormente (como se indica en la sección {==XREFThickClientSQLAccount==}) utilizando el protocolo TDS en texto claro. Aunque el inicio de sesión está cifrado con TLS, todo el tráfico restante enviado entre el cliente y la base de datos{||s} no está cifrado, como se muestra en la captura de paquetes a continuación:

{==XREFScreenshot==}
#### Impacto: Alto
Si un atacante pudiera interceptar este tráfico, podría ver y potencialmente modificar cualquier información enviada entre el cliente y el servidor de base de datos{||s}. Esto podría incluir información sensible {==personal o financiera==}.
#### Probabilidad: Bajo
Un atacante necesitaría interceptar el tráfico como parte de un ataque de Man in the Middle (MitM) activo o pasivo. Existen varias técnicas que podrían utilizarse para llevar a cabo este ataque, como comprometer la infraestructura de red o el envenenamiento ARP.
#### Recomendación
Se recomienda configurar tanto la aplicación cliente como el servidor para utilizar cifrado TLS, como se indica en el siguiente artículo de Microsoft:

[https://docs.microsoft.com/en-us/sql/database-engine/configure-windows/enable-encrypted-connections-to-the-database-engine]()
