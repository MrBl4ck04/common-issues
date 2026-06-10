---
category: "MOB-PLF"
cvss: "N/A"
---
### Uso de Funciones Inseguras
El análisis estático del archivo {==APK/IPA==} reveló que se están utilizando una serie de funciones inseguras. La siguiente tabla es un resumen de las funciones identificadas:

{==TABLE listing insecure functions reported by MobSF==}

{==Funciones criptográficas débiles en uso==} Cabe señalar que las funciones criptográficas, como {==Generador de Números Aleatorios y Java Hash Code==}, se consideran algoritmos criptográficamente débiles, lo que puede dar lugar a colisiones que podrían ser explotadas por atacantes. En algunos casos, la resistencia a colisiones puede no ser necesaria y, por lo tanto, estos algoritmos no representarían un riesgo de seguridad.
#### Impacto: Medio
Un atacante puede potencialmente realizar ataques de desbordamiento que pueden afectar la lógica de la aplicación y potencialmente llevar a la ejecución de código malicioso. {==OPTION Weak Crypto Function==} El uso de algoritmos criptográficamente débiles podría permitir a los atacantes descifrar y acceder a datos no autorizados.
#### Probabilidad: Bajo
La explotación exitosa de este problema requerirá un tiempo y recursos significativos. {==OPTION Debido a limitaciones de tiempo, Dionach no intentó explotar las vulnerabilidades identificadas en estas funciones.==}
#### Recomendación
Se recomienda revisar estas funciones y, donde sea posible, reemplazarlas con alternativas seguras. {==OPTION Ejemplos de funciones seguras pueden encontrarse en las siguientes URLs:==}

{==Provide links to secure alternatives to the weak functions listed above==}

De lo contrario, {==CLIENTNAME==} debería realizar una evaluación de riesgos para evaluar si el uso de funciones inseguras es un riesgo aceptable dentro de la organización.
