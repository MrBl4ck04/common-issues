---
category: "UPD"
cvss: "TBC"
---
### Versión Desactualizada de OpenSSH
El sistema{s||} afectado{s||} parece{n||} ejecutar {versiones desactualizadas||una versión desactualizada} de OpenSSH. La última versión estable de OpenSSH es {==VERSION==}.

{==HOSTS==}

El número{s||} de versión puede obtenerse del banner{s||} de OpenSSH, como se muestra a continuación:

```
$ nc {==HOST==} 22

{==VERSION BANNER==}
```

La{s||} versión{es||} en ejecución de OpenSSH {están||está} afectada{s||} por una serie de vulnerabilidades, entre las que se incluyen:

 * {==Filtración de información==}
 * {==Ataques de denegación de servicio==}

Más información sobre las vulnerabilidades de seguridad presentes en versiones antiguas de OpenSSH puede encontrarse en el siguiente enlace:

[https://www.openssh.com/security.html]()

{==OPTION==} Cabe señalar que esta información de versión fue obtenida del banner del servicio, por lo que este problema podría ser un falso positivo si se han aplicado parches de seguridad retroportados.
#### Impacto: Alto
Un atacante anónimo podría {==potencialmente explotar estas vulnerabilidades para obtener acceso no autorizado, extraer información sensible o realizar un ataque de denegación de servicio contra el servidor==}. Adicionalmente, el uso de versiones antiguas de software podría introducir vulnerabilidades que están mitigadas en versiones más recientes.
#### Probabilidad: Bajo
Si bien existe un gran número de vulnerabilidades, muchas de ellas requieren acceso autenticado o configuraciones específicas para ser explotables.
#### Recomendación
Si el servicio OpenSSH en ejecución está empaquetado como parte de una distribución del sistema operativo, verifique que la distribución siga siendo mantenida y utilice el gestor de paquetes de la distribución para comprobar que no haya actualizaciones de seguridad pendientes.

{==OPTION==} El siguiente comando verifica la disponibilidad de actualizaciones en la distribución {==IDENTIFIED_DISTRO==}:

De lo contrario, actualice manualmente a la última versión de OpenSSH. Consulte [https://www.openssh.com]() para más información.
