---
category: "APP-CNF"
cvss: "5.3"
---
### WebDAV Expone la Dirección IP Interna
{Los servidores web||El servidor web} listados anteriormente exponen {sus||su} dirección{es IP||es IP} interna{s||} a través de la interfaz WebDAV. Esta información puede ser útil para un atacante.

{==OPTION==} Nótese que el requisito 1.4.5 del estándar PCI DSS establece que las direcciones IP internas no deben ser divulgadas.
#### Impacto: Bajo
Se expone información innecesaria del sistema.
#### Probabilidad: Medio
Esta información está fácilmente disponible mediante escaneo automatizado o inspección manual.
#### Recomendación
Deshabilitar WebDAV si esta funcionalidad no se utiliza. El siguiente enlace contiene instrucciones sobre cómo hacerlo en IIS 5.

[https://support2.microsoft.com/default.aspx?kbid=241520]()
