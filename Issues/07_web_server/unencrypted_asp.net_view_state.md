---
category: "APP-DAT"
cvss: "5.3"
---
### View State de ASP.NET Sin Cifrar
El View State no está cifrado en {los sitios web afectados||el sitio web afectado} listados anteriormente. El campo oculto "ViewState" se utiliza para la gestión de estado entre publicaciones de páginas en ASP.NET. No está cifrado por defecto, ya que solo se codifica utilizando Base64. En el campo View State puede encontrarse información sensible o información útil para un atacante.

{==OPTION ViewState Mac and Encryption disabled==}Además, un atacante podría ser capaz de manipular el ViewState para obtener ejecución remota de código en el servidor que aloja el sitio web. {==OPTION ViewState MAC and/or Encryption enabled==}Además, un atacante que pueda obtener la Machine Key podría ser capaz de manipular el ViewState para obtener ejecución remota de código en el servidor que aloja el sitio web.
#### Impacto: Medio
No se encontró información sensible y, si se divulga alguna información, lo más probable es que sea información del sistema. Sin embargo, un atacante que pueda obtener la Machine Key podría ser capaz de ejecutar comandos arbitrarios en el servidor que aloja el sitio web.
#### Probabilidad: Bajo
No se encontró información del sistema ni sensible en los campos de View State codificados, por lo que es poco probable que se divulgue en futuras modificaciones del software.
#### Recomendación
Considerar implementar el cifrado del View State de ASP.NET. Nótese que esto puede tener un impacto en el rendimiento. Visitar el siguiente enlace para más información.

{==ASP.NET 2.0==}
[https://docs.microsoft.com/en-us/previous-versions/dotnet/articles/aa479501(v=msdn.10)]()

{==ASP.NET 3.5==}
[https://docs.microsoft.com/en-us/previous-versions/dotnet/netframework-3.0/ms178199(v=vs.85)]()
