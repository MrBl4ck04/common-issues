---
category: "PRC"
cvss: "6.8"
---
### Estaciones de Trabajo Desbloqueadas y Desatendidas
Durante las pruebas, se observó que varias estaciones de trabajo estaban desbloqueadas y desatendidas, incluyendo en {==AREAS==}.

{==PHOTO==}

{==OPTION==} Nótese que no se observó implementado el bloqueo automático de sistemas (véase la sección {==XREFNoAutomaticWorkstationLocking==}).

{==OPTION==} Nótese que, aunque las estaciones de trabajo estaban configuradas para bloquearse automáticamente, esto solo ocurría después de {==NUMBER==} minutos.
#### Impacto: Medio
La confidencialidad e integridad de cualquier dato accedido desde una estación de trabajo desbloqueada no puede garantizarse. La responsabilidad y el no repudio serían imposibles ya que no hay forma de asegurar que una acción determinada fue realmente realizada por la cuenta de usuario registrada. Esto podría resultar en acceso no autorizado a información sensible de la organización.
#### Probabilidad: Medio
La mayoría del personal parecía bloquear sus estaciones de trabajo al abandonarlas. {==OPTION==} La distribución de las oficinas hace poco probable que un ataque de este tipo pasara desapercibido, reduciendo así la probabilidad de que las estaciones de trabajo desatendidas sean comprometidas.
#### Recomendación
Se recomienda implementar y verificar el bloqueo automático de estaciones de trabajo desatendidas. Esto puede lograrse mediante la Directiva de Grupo, configurando el protector de pantalla para que se active después de un tiempo determinado y protegiéndolo con contraseña. Adicionalmente, asegúrese de que todo el personal conozca el proceso (tecla Windows + L) para bloquear una estación de trabajo, y que se realice capacitación a los usuarios para motivarlos a hacerlo.
