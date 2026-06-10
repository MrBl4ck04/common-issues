---
category: "PRV"
cvss: "TBC"
---
### Recurso Compartido NFS Mal Configurado
El sistema{s||} afectado expose{s||} un recurso compartido de Network File System (NFS) que es legible por todos (legible por "Everyone"). Un atacante puede montar el recurso compartido NFS para obtener acceso a cualquier archivo.

Como prueba de concepto, fue posible montar el recurso compartido NFS y listar los archivos de la carpeta {==FOLDERNAME==}:

```
mount -t nfs HOST:/Folder /mnt/
```

{==SCREENSHOT_FOLDER_CONTENT==}
#### Impacto: Medio
Un atacante no autenticado podría acceder a {==documents==} u otra información sensible almacenada en el recurso compartido NFS. {==OPTION==} Además, también podría modificar cualquier información almacenada en dichos archivos o agregar código malicioso.
#### Probabilidad: Medio
Es sencillo identificar esta configuración.{==OPTION==} No se identificó información sensible en el recurso compartido NFS.
#### Recomendación
Se recomienda revisar si el acceso NFS a {these systems||this system} es necesario. En caso afirmativo, aplicar restricciones de control de acceso apropiadas tanto a nivel del sistema de archivos como del host. Para garantizar que no se permita el acceso anónimo, configurar el archivo "exports" y agregar los hosts conocidos y de confianza que requieran acceso. Asegurarse de que los archivos no sean legibles ni modificables por cualquier usuario, y permitir únicamente el acceso a quienes estén autorizados.

Para más información, consulte la siguiente URL:

[https://access.redhat.com/documentation/en us/red_hat_enterprise_linux/5/html/deployment_guide/s1 nfs security]()
