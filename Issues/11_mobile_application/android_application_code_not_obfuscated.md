---
category: "MOB-REV"
cvss: "2.4"
---
### Código de la Aplicación Android Sin Ofuscación
La aplicación Android {==XREFAppName==} está compilada de tal manera que el código no está ofuscado. Como resultado, un atacante puede descompilar el archivo del paquete de aplicación Android (APK) y recuperar el código fuente de la aplicación. Se puede identificar información sensible como {==claves criptográficas, servicios web, claves API y tokens==}. Además, un atacante puede leer el código fuente de la aplicación y potencialmente alterar su funcionalidad {==(ver sección XREF-NoTamperingDetection)==}.

{==El siguiente ejemplo muestra un fragmento de código extraído de la clase Java XREF. ==}
{==XREF CODIFY(o SCREENSHOT)==}
{==NOTA Si almacenan mucha información sensible, la probabilidad debe aumentarse y ajustarse manteniendo el problema de forma independiente==}
#### Impacto: Medio
El código fuente de la aplicación queda expuesto. Un atacante podría identificar información sensible como {==claves API de los sistemas de soporte utilizados por la aplicación==}. Además, un atacante podría modificar la aplicación para eludir las protecciones y varios controles del lado del cliente. Finalmente, leer el código de la aplicación permitiría a un atacante que busca explotar vulnerabilidades adicionales obtener una mejor comprensión de cómo funciona. {==OPTION==} Esto también podría llevar al robo de propiedad intelectual, como que un competidor robe partes del código fuente de la aplicación.
#### Probabilidad: Bajo
Descompilar una aplicación es relativamente fácil de lograr utilizando herramientas disponibles públicamente; sin embargo, un atacante tendría que estar motivado para atacar la aplicación de {==CLIENTNAME==} de esta manera y buscar información sensible. {==Adicionalmente, no se encontró información sensible evidente tras revisar el código fuente.==}
#### Recomendación
Se recomienda utilizar herramientas que ofusquen el código fuente de Android. El siguiente artículo analiza varios mecanismos de protección que pueden implementarse en una aplicación Android para disuadir a los atacantes de manipularla:

[https://www.dionach.com/blog/android-binary-protection-methods]()

Cabe señalar que las herramientas de ofuscación aumentan la dificultad de comprender el código ofuscado; sin embargo, no impiden que un atacante determinado y hábil realice ingeniería inversa de la aplicación.
