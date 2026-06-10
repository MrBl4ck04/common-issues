---
category: "CNF"
cvss: "5.3"
---
### Servicio IDENT en Uso
El{||Los} sistema{s||} afectado{s||} {ejecuta||ejecutan} el servicio "ident" en el puerto TCP 113. Este servicio permite a un atacante identificar el contexto de usuario de un demonio de aplicación determinado en un puerto elegido. {==OPTION==} Por ejemplo, es posible identificar que el servicio {==SERVICE==}, que se ejecuta en el puerto TCP {==NUMBER==}, corre bajo el contexto del usuario "{==ROLE==}", como se muestra a continuación:

```
#./ident-user-enum.pl {==IPADDRESS==} {==PORT==}
{==OUTPUT==}
```
#### Impacto: Bajo
Se expone información innecesaria del sistema.
#### Probabilidad: Medio
Este hallazgo es relativamente sencillo de identificar y explotar.
#### Recomendación
Se recomienda deshabilitar este servicio o actualizar las restricciones del firewall para permitir el acceso únicamente desde fuentes de confianza.
