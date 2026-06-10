---
category: "UPD"
cvss: "TBC"
---
### Versión Desactualizada de Samba
La{s||} versión{es||} de Samba utilizada{s||} por el host{s||} afectado{s||} está{n||} desactualizada{s||}. Samba parece ejecutar la versión {==5.1.6==}. {==La última versión estable de Samba es 4.9.11==}.

{==HOSTS==}

La{s||} versión{es||} identificada{s||} podría{n||} ser vulnerable{s||} a:

 * Desbordamiento de buffer en smbd, que podría resultar en ejecución remota de código ({==CVE-2004-0882..==}).
 * Ataques de denegación de servicio ({==CVE-2004-0930==}).

Más información sobre las posibles vulnerabilidades de seguridad asociadas a versiones antiguas de Samba puede encontrarse en la siguiente página:

[http://www.samba.org/samba/history/security.html]()
#### Impacto: Medio
Existen una serie de vulnerabilidades en las versiones de Samba identificadas durante las pruebas, que podrían permitir a un atacante comprometer el sistema{s||} o causar una denegación de servicio.
#### Probabilidad: Bajo
Existen varios exploits para Samba disponibles públicamente y bien documentados. Sin embargo, en algunos casos se requieren opciones de configuración específicas para que sean explotables.
#### Recomendación
Se recomienda actualizar a las últimas versiones compatibles de Samba. Consulte el sitio web del fabricante a continuación para más detalles:

[https://www.samba.org/samba/download]()
