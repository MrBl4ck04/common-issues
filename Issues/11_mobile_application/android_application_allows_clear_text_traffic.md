---
category: "TBA"
cvss: "TBA"
---
### Aplicación Android Permite Tráfico en Texto Claro
La aplicación Android permite el uso de tráfico en texto claro, como se describe en el archivo de manifiesto:

AndroidManifest.xml
{==Part of the file where android:usesCleartextTraffic="true" ==}

{==OPTION==} Cabe señalar que, aunque el manifiesto de la aplicación permite el uso de tráfico en texto claro, todas las comunicaciones con {==el servidor API==} se realizaron mediante HTTPS.
#### Impacto: Medio
Un atacante podría interceptar y manipular el tráfico de la aplicación, lo que podría permitirle realizar ataques adicionales, como {==mostrar texto arbitrario a la víctima==}.
#### Probabilidad: Bajo
Un atacante necesitaría realizar un ataque de man-in-the-middle.
#### Recomendación
Se recomienda deshabilitar el tráfico en texto claro. Esto puede hacerse configurando el atributo "android:usesCleartextTraffic" en "false" en el archivo de manifiesto de la aplicación ("AndroidManifest.xml").
