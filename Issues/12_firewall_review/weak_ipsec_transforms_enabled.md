---
category: "CRY"
cvss: "3.7"
---
### Transformadas IPsec Débiles Habilitadas
El firewall{s a continuación están|| HOSTNAME está} configurado para utilizar algoritmos de hash y cifrado considerados débiles, como {==MD5 and DES==}. Las transformadas débiles admitidas se listan{ en la tabla||} a continuación:

{==TRANSFORM_OR_TABLE==}
#### Impacto: Medio
Un atacante podría potencialmente descifrar o modificar el tráfico enviado a través de estas conexiones VPN. Esto podría resultar en la exposición o manipulación de información confidencial.
#### Probabilidad: Bajo
Aunque existen debilidades conocidas en estos algoritmos, explotarlas requeriría un alto nivel de habilidad técnica y una capacidad computacional significativa. Además, un atacante necesitaría interceptar el tráfico.
#### Recomendación
Se recomienda deshabilitar las transformadas más débiles y requerir el uso de algoritmos más robustos como AES-256-SHA.

{==OPTION==} Tenga en cuenta que puede ser necesaria una actualización del software ASA para admitir el rango más completo de cifrados de cifrado modernos.
