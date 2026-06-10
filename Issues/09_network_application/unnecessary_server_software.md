---
category: "CNF"
cvss: "N/A"
---
### Software Innecesario en Servidores
Se observó que muchos de los servidores de la red de {==CLIENTNAME==} tenían instalado software innecesario. Como ejemplo, el servidor {==SERVERNAME==} fue encontrado con el siguiente software potencialmente innecesario instalado:

{==BULLET_LIST_OF_SOFTWARE==}

{==OPTION)==} En muchos casos, también se observó que ejecutaban versiones antiguas e inseguras (véase la sección {==XREFOldThirdPartySoftware==}).
#### Impacto: Medio
El software innecesario incrementa considerablemente la superficie de ataque del sistema, especialmente en el caso de software orientado al exterior, como los plugins de navegadores web. Además, su presencia en los servidores indica debilidades en los procesos de gestión de cambios y de hardening de sistemas.
#### Probabilidad: Medio
Se observó la presencia de software innecesario en un gran número de sistemas{==, and in many cases it was outdated.==}
#### Recomendación
Se recomienda revisar los procedimientos de gestión de cambios y hardening de sistemas para garantizar que no se instale software innecesario en los sistemas en producción, y que cuando se instale software exista un caso de negocio claro y justificado. Eliminar cualquier software innecesario de los servidores existentes y asegurarse de que el software restante se mantenga actualizado con los últimos parches de seguridad.
