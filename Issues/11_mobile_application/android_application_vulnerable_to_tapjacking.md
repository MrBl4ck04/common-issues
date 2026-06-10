---
category: "MOB-PLF"
cvss: "1.7"
---
### Aplicación Android Vulnerable a Tapjacking
La aplicación Android es vulnerable a Tapjacking, una vulnerabilidad que permite a una aplicación maliciosa superponer elementos falsos de interfaz de usuario sobre una actividad (una sola pantalla) de la aplicación vulnerable, con el fin de engañar a la víctima para que haga clic en algo de forma no intencionada.
{==OPTION (si se utilizó PoC de MWR)==} Esto puede observarse en el siguiente ejemplo de prueba de concepto, donde un cuadro de diálogo de "Términos y Condiciones" se coloca sobre el botón {==XREF==} de la aplicación.
{==SCREENSHOT==}

Como resultado, un atacante podría crear mediante ingeniería social una situación en la que una víctima sea dirigida a realizar acciones involuntariamente en la aplicación Android. Para obtener más información sobre esta vulnerabilidad, consulte el siguiente artículo:

[https://developer.android.com/privacy-and-security/risks/tapjacking]()
#### Impacto: Medio
Un usuario podría ser manipulado para realizar acciones no intencionadas en la aplicación, lo que podría potencialmente llevar a que datos sensibles {==como XREF==} sean expuestos, o afectar la responsabilidad de las acciones realizadas en la aplicación.
#### Probabilidad: Bajo
Esto sería difícil de explotar, ya que además de requerir un elemento de ingeniería social, también dependería de que existan configuraciones específicas en el dispositivo de la víctima. Esto se debe a que las versiones más recientes del sistema operativo Android requieren que se otorguen permisos específicos antes de permitir elementos superpuestos y, además, algunos fabricantes han solucionado este problema a nivel del sistema operativo Android. Un atacante necesitaría dedicar tiempo y recursos para atacar la aplicación de esta manera.
#### Recomendación
Para garantizar que no sea posible realizar ataques de Tapjacking en las actividades sensibles de la aplicación, se recomienda configurar el atributo "filterTouchesWhenObscured" en true en las vistas sensibles de la aplicación. Esto puede hacerse programáticamente o configurando este valor en los archivos de diseño de las actividades.

Por favor, consulte los siguientes enlaces para obtener más información:

[https://developer.android.com/reference/android/view/View#attr_android:filterTouchesWhenObscured]()
[https://developer.android.com/reference/android/view/View#setFilterTouchesWhenObscured(boolean)]()
