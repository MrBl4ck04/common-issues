---
category: "CNF"
cvss: "N/A"
---
### Restablecimiento de Contraseña de Autoservicio Deshabilitado
La revisión de la configuración actual relacionada con la funcionalidad de restablecimiento de contraseñas identificó que la función de restablecimiento de contraseña de autoservicio estaba deshabilitada:

{==SCREENSHOT==}

Si se habilita, los usuarios podrán restablecer su contraseña de forma autónoma en Azure AD y ya no necesitarán contactar a los administradores ni al servicio de asistencia técnica para los restablecimientos de contraseña.
#### Impacto: Medio
Las políticas de restablecimiento de contraseñas utilizadas por el personal de asistencia técnica pueden introducir contraseñas débiles comunes. Estas contraseñas pueden no ser actualizadas por los usuarios y podrían resultar en el compromiso de cuentas. Además, los usuarios cuyas contraseñas hayan sido comprometidas no podrán cambiarlas de forma oportuna.
#### Probabilidad: Bajo
Un atacante necesitaría abusar del procedimiento actual de restablecimiento de contraseñas, lo que requiere un componente de ingeniería social.
#### Recomendación
Se recomienda considerar habilitar la funcionalidad de restablecimiento de contraseña de autoservicio. Para más información, consulte la siguiente URL:

[https://learn.microsoft.com/en-us/azure/active-directory/authentication/concept-sspr-howitworks]()
