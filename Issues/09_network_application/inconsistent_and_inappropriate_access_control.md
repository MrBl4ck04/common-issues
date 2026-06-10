---
category: "PRV"
cvss: "TBC"
---
### Control de Acceso Inconsistente e Inadecuado
La inspección de varios recursos compartidos de red en los sistemas objetivo reveló que el control de acceso no se aplica de manera consistente, y en algunos casos, un usuario con bajos privilegios ("{==USER==}") puede acceder a datos sensibles como contraseñas o copias de seguridad, como se muestra en los siguientes ejemplos, {==with sensitive information masked where displayed==}.

{==EXAMPLES==}

Adicionalmente, varios recursos compartidos eran modificables por un usuario con bajos privilegios ("{==USER==}"). Por ejemplo, el siguiente directorio contiene {==OPTION installation files|software updates|live website files==} y puede ser escrito:

{==EXAMPLE==}

Como resultado, el malware podría propagarse a estos recursos compartidos, lo que podría permitir que el ransomware se extienda rápidamente por la red de {==CLIENT==}. Además, existen varias técnicas para capturar los hashes de contraseñas de Windows de usuarios del dominio modificando el contenido de recursos compartidos con permisos de escritura, lo que podría permitir a un atacante descifrar estos hashes fuera de línea o retransmitir las conexiones net-NTLM de los usuarios a otros sistemas para comprometerlos. Para un listado completo de los recursos compartidos de archivos con permisos de escritura identificados, consulte {==APPENDIX==}.

{==OPTION: Please note that due to the large number of servers and workstations within the scope of the test, a sampling approach was used to discover sensitive files. As a result, there might be additional sensitive files accessible by low privileged users which are not listed above.==}
#### Impacto: Alto
Una gran cantidad de datos sensibles puede ser accedida de forma inadecuada por el usuario con bajos privilegios "{==USER==}", incluyendo archivos de configuración que contienen contraseñas. {==OPTIONAL It is also possible to modify data, or add malicious application code or malware intended to enable further network compromise.==}
#### Probabilidad: Alto
Los recursos compartidos de red y la configuración de control de acceso identificados podrían ser encontrados y explotados por un atacante con acceso a la red interna.
#### Recomendación
Se recomienda revisar todos los recursos compartidos de red{==, including those created by other applications or systems,==} para asegurarse de que se aplique un control de acceso adecuado. Asegúrese de que este control de acceso se aplique de manera consistente, utilizando la membresía en grupos de seguridad de dominio siempre que sea posible. El siguiente artículo contiene más información sobre la auditoría de recursos compartidos de archivos:

[https://www.dionach.com/blog/shareaudit-the-file-share-auditing-tool]()
