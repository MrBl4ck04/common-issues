---
category: "TBA"
cvss: "TBA"
---
### Uso de Cuentas Administrativas Compartidas
Una revisión de la configuración del firewall{s||} siguiente{s||} reveló que se utilizan cuentas administrativas compartidas para gestionar el dispositivo{s||}.

{==Table listing devices and usernames that indicate shared nature==}
#### Impacto: Medio
El uso de cuentas compartidas implica la pérdida de trazabilidad de las acciones realizadas por esa cuenta, lo que dificulta atribuir actividades maliciosas a personas específicas. Además, el uso de cuentas compartidas aumenta la probabilidad de que las contraseñas queden expuestas innecesariamente.
#### Probabilidad: Medio
La contraseña de la{==s==} cuenta{==s==} administrativa{==s==} {==is || are==} conocida por un número reducido de usuarios de confianza. Es posible que {==it is || they are==} también sea conocida fuera de ese grupo, especialmente si la{==s==} contraseña{==s==} {==is || are==} reutilizada en otras cuentas y sistemas, o si no {==was || were==} actualizada cuando ex empleados con acceso abandonaron la organización.
#### Recomendación
Se recomienda evitar el uso de cuentas compartidas, utilizando en su lugar cuentas nominativas e identificables de forma única. Además, considerar el uso de autenticación con Active Directory o un servidor de autenticación centralizado siempre que sea posible, lo que permitiría gestionar las cuentas de forma centralizada. {==OPTION if Cisco==} Para obtener información sobre cómo configurar la autenticación, autorización y contabilidad centralizada en Cisco ASA, consulte el siguiente enlace:

[https://www.dionach.com/blog/cisco-asa-firewall-hardening/#central_aaa]()
