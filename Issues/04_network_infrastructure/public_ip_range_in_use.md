---
category: "NET"
cvss: "4.0"
---
### Uso de Rango de IP Público en Red Interna
La red interna {==DESCRIPTION==} está utilizando un rango de direcciones IP públicas ({==RANGE==}), en lugar de uno de los rangos de red privada definidos en el RFC 1918. Esta dirección IP pertenece a un rango propiedad de "{==OWNER==}", como se muestra a continuación:

$ whois {==RANGE==}
```
WHOISDATA
```
#### Impacto: Medio
El uso de un rango de IP público para una red interna podría resultar en que el tráfico interno sea enrutado involuntariamente hacia sistemas externos, o causar problemas de conectividad en caso de que sea necesario comunicarse con la red pública real. {==OPTION==} Sin embargo, el acceso a Internet no está disponible dentro de la red y, por tanto, este problema actualmente no tiene impacto en la seguridad.
#### Probabilidad: Medio
Los problemas de conectividad solo surgirían si los usuarios internos necesitan acceder a sistemas propiedad de {==OWNER==}, o si el enrutamiento interno está mal configurado para enviar tráfico al exterior.
#### Recomendación
Se recomienda considerar el uso de un rango de direcciones IP interno designado para la red, con el fin de evitar posibles problemas en caso de que los sistemas necesiten comunicarse con sistemas externos propiedad de {==OWNER==}. Una lista de rangos de IP específicamente asignados para uso interno está disponible en la siguiente URL:

https://en.wikipedia.org/wiki/Private_network
