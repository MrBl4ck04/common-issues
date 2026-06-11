---
category: "NET"
cvss: "8.8"
---
### Acceso Anónimo al Servicio FTP
El servicio FTP (Protocolo de Transferencia de Archivos) disponible en los sistemas afectados permite acceso anónimo sin necesidad de autenticación. Adicionalmente, se encontraron archivos con información potencialmente sensible accesibles mediante esta conexión anónima.

{==Lista de sistemas afectados==}

{==Descripción de archivos accesibles de forma anónima==}
#### Impacto: Bajo
El acceso de lectura, escritura y ejecución puede estar habilitado. Un atacante podría descargar información sensible simplemente teniendo acceso a la red, o cargar archivos maliciosos si el permiso de escritura está habilitado.
#### Probabilidad: Medio
Los servidores FTP con acceso anónimo pueden ser fácilmente descubiertos utilizando herramientas de escaneo automatizadas y son un objetivo común para los atacantes.
#### Recomendación
- Restringir el acceso al servicio FTP únicamente a usuarios autenticados, eliminando el acceso anónimo.
- Considerar reemplazar FTP con protocolos más seguros como SFTP o FTPS, que cifran la comunicación.
- Si el servicio FTP no es necesario, deshabilitarlo completamente.
- Revisar y restringir los permisos de los archivos y directorios accesibles mediante FTP.
