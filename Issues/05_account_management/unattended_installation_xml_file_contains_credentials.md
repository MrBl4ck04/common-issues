---
category: "PWD"
cvss: "8.4"
---
### Archivo XML de Instalación Desatendida Contiene Credenciales
Se encontró un archivo XML de instalación desatendida en el directorio {==C:\Windows\Panther==} del sistema{s||} afectado{s||}, que contenía la contraseña de la cuenta de administrador local, como se muestra a continuación.

C:\Windows\Panther\unattend.xml
```
<UserAccounts>
  <AdministratorPassword>
    <PlainText>true</PlainText>
    <Value>MASKEDPASSWORD</Value>
  </AdministratorPassword>
</UserAccounts>
```

El archivo "unattend.xml" es utilizado por Sysprep como parte del proceso de instalación desatendida.

{==OPTION==} Nótese que esta contraseña también es reutilizada en {==otros sistemas del dominio.==}
#### Impacto: Alto
Un atacante que obtenga esta contraseña obtendría el control total sobre el sistema, permitiéndole acceder a cualquier dato almacenado en él. Esto podría resultar en el compromiso completo de la red, ya que la contraseña es reutilizada en otros sistemas, como se discute en la sección {==XREFLocalAdminPasswordReuse==}. {==OPTION==}
#### Probabilidad: Alto
Los archivos XML de instalación desatendida son una fuente habitual de contraseñas, y el archivo puede ser leído por cualquier usuario autenticado.
#### Recomendación
Se recomienda deshabilitar la cuenta de Administrador local si no es necesaria. Alternativamente, considere implementar la Solución de Contraseña de Administrador Local de Windows (Windows LAPS), que cambia automáticamente la contraseña del Administrador a una contraseña única y robusta en cada sistema, cambia la contraseña cada dos semanas y almacena las contraseñas en Active Directory. Consulte el siguiente artículo para más información:

[https://learn.microsoft.com/en-us/windows-server/identity/laps/laps-overview]()
