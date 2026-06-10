---
category: "UPD"
cvss: "4.7"
---
### Redirección de URL en Dell OpenManage
Se detectó en el sistema{s||} afectado{s||} una vulnerabilidad en el portal de administración web de Dell OpenManage que permite a los atacantes redirigir al usuario a cualquier URL. Este problema afecta a versiones de Dell OpenManage anteriores a "6.2", como se detalla en el siguiente enlace:

[https://www.securityfocus.com/bid/40247]()

Un usuario podría ser engañado para hacer clic en una URL especialmente diseñada que lo redirige a una página de inicio de sesión falsa de Dell OpenManage. Las credenciales enviadas podrían entonces ser capturadas y el usuario ser redirigido de vuelta al servidor real sin darse cuenta de que algo inusual ocurrió.

El enlace a continuación demuestra esta vulnerabilidad al redirigir a un usuario de Dell OpenManage de {==CLIENTNAME==} al sitio web de Dionach.

{==URL?file=https://www.dionach.com==}

Un atacante podría intentar enmascarar el contenido completo de la URL incluyendo el enlace en un correo electrónico en el siguiente formato:

{==MASKED URL==}
#### Impacto: Alto
Las credenciales de los usuarios podrían ser capturadas sin que estos lo noten. Dado que para acceder a Dell OpenManage se utilizan credenciales de dominio, esto podría derivar en el compromiso de otros sistemas.
#### Probabilidad: Bajo
Un usuario malicioso necesitaría estar motivado para atacar a {==CLIENTNAME==} con esta vulnerabilidad. Además, se requeriría un componente de ingeniería social.
#### Recomendación
Se recomienda considerar la actualización de Dell OpenManage a la última versión, o deshabilitar el servicio si no es estrictamente necesario. Adicionalmente, se sugiere filtrar el acceso al mismo permitiendo únicamente direcciones IP de confianza.
