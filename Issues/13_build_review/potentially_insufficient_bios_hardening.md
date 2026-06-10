---
category: "CNF"
cvss: "N/A"
---
### Posible Fortalecimiento Insuficiente del BIOS
Se identificó una serie de configuraciones de fortalecimiento adicionales en el BIOS que no estaban aplicadas en el equipo{s||}.

| Nombre | Configuración Actual | Configuración Recomendada |
| ---- | ------------------ | ------------------- |
| {==Secure Boot==} | Deshabilitado | Habilitado |

{==OPTION==} Tenga en cuenta que puede no ser posible implementar Secure Boot con el sistema operativo actual.
#### Impacto: Medio
Un atacante que obtenga acceso root al sistema operativo Linux podría aprovechar dispositivos de hardware habilitados en el BIOS que no son necesarios para llevar a cabo actividades no autorizadas. Esto podría resultar en una mayor exposición del sistema debido a que algunas opciones de seguridad, como TXT, se encuentran deshabilitadas.
#### Probabilidad: Bajo
El fortalecimiento insuficiente del BIOS puede incrementar la superficie de ataque del sistema y podría impedir el uso de ciertas características de seguridad del sistema operativo {==OPTION==} como Device Guard, tal como se analiza en la sección {==XREFVirtualisationBasedSecurityDisabled==}. {==OPTION==} Existen restricciones a nivel del sistema operativo que impedirían el uso de la mayoría de estos dispositivos de hardware.
#### Recomendación
Se recomienda asegurarse de que el BIOS esté correctamente fortalecido, con los dispositivos innecesarios deshabilitados y todas las características de seguridad relevantes configuradas. Tenga en cuenta que si en futuras implementaciones se utiliza hardware diferente, pueden requerirse pasos adicionales de fortalecimiento del BIOS.

Considerar crear un proceso de fortalecimiento documentado para cada sistema utilizado, con una especificación formal de cómo debe configurarse el BIOS.
