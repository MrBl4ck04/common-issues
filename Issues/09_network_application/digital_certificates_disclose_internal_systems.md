---
category: "CNF"
cvss: "5.3"
---
### Certificados Digitales Revelan Sistemas Internos
{Los siguientes servicios||El servicio en la URL} utilizan{|| un} certificado{s||} digital{es||} que revelan{||a} sistemas internos en los campos indicados del certificado:

{==URL==}
```
{==Subject: hostname.localdomain==}
{==Issuer: internal CA==}
{==CRL Distribution Points:==}
{==Authority Information Access:==}
```
#### Impacto: Bajo
Se expone información innecesaria del sistema. Aunque de forma aislada esta información puede no ser significativa, la acumulación de datos sobre sistemas internos e infraestructura de red puede ayudar a un atacante a elaborar una estrategia de ataque.
#### Probabilidad: Medio
Esta información puede obtenerse intentando conectarse al servicio{s||} e inspeccionando el certificado{s||} digital{es||}.
#### Recomendación
Se recomienda asegurarse de que todos los servicios disponibles externamente utilicen un certificado digital {==issued to the correct external domain name and ==}firmado por una autoridad de certificación de confianza externa (véase la sección {==XREF_Untrusted==}).
