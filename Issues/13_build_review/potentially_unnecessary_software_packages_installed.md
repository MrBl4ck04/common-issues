---
category: "CNF"
cvss: "N/A"
---
### Paquetes de Software Potencialmente Innecesarios Instalados
Se encontró una serie de paquetes de software potencialmente innecesarios instalados en el {==Linux laptop==}, listados a continuación:

 * {==LIST==}

{==OPTION==} Además, se observó la presencia de archivos de configuración de una gran cantidad de paquetes predeterminados en el sistema, aunque los propios paquetes habían sido eliminados.
#### Impacto: Medio
Un atacante podría aprovechar vulnerabilidades en los paquetes innecesarios instalados o utilizar dichas herramientas para llevar a cabo ataques contra otros sistemas. Esto podría resultar en una mayor superficie de ataque y en el uso de estas herramientas para comprometer otros sistemas de la red.
#### Probabilidad: Bajo
Un atacante necesitaría explotar una vulnerabilidad en uno de estos paquetes, o encontrar la manera de utilizar dichos paquetes en ataques contra otros sistemas.
#### Recomendación
Se recomienda realizar una revisión manual de todos los paquetes instalados y eliminar aquellos que no sean estrictamente necesarios. Asegurarse de que los paquetes se eliminen completamente utilizando el {=="purge" command in apt==}, lo que también eliminará los archivos de configuración asociados. Cuando se agregue software adicional a la imagen del sistema, sus dependencias también deben revisarse con el objetivo de mantener la imagen del sistema lo más mínima posible.
