---
category: "TBA"
cvss: "TBA"
---
### Filtración de Datos en el Pasteboard y Portapapeles de Aplicaciones Móviles
{==NOTE Depending on the sensitivity of the application, the risk level can be increased or issue removed==}
Las aplicaciones móviles para {==iOS and Android==} no restringen de manera suficiente la funcionalidad del portapapeles, permitiendo a los usuarios copiar y pegar datos desde el portapapeles global del sistema.

Las aplicaciones móviles no utilizan su propio pasteboard privado y personalizado. Como resultado, cuando se selecciona texto y se presiona "Cortar" o "Copiar", una copia de estos datos queda almacenada en el portapapeles del dispositivo y resulta accesible para cualquier aplicación.
#### Impacto: Medio
Un usuario malicioso podría obtener acceso a datos sensibles almacenados en el pasteboard tras el uso de la funcionalidad "Copiar" y "Pegar".{==OPTION==} Sin embargo, no se observó que las aplicaciones gestionaran datos sensibles.
#### Probabilidad: Bajo
Un portapapeles mal configurado es accesible por cualquier aplicación, por lo que sería relativamente sencillo acceder a cualquier información sensible almacenada en él. No obstante, el usuario primero tendría que copiar texto al portapapeles antes de que el atacante pudiera acceder a dicha información.
#### Recomendación
Para iOS, se recomienda implementar un pasteboard privado para la aplicación. Esto puede hacerse utilizando el siguiente fragmento de código:

```
UIPasteboard *userPasteBoard = [UIPasteboard pasteboardWithName:@"AppDefinedCustomPasteboard"] create:YES];
userPasteBoard.persistent = YES;
```

Consulte la siguiente referencia para más detalles:

[https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIPasteboard_Class]()

Alternativamente, considere deshabilitar las operaciones del pasteboard a menos que sean estrictamente necesarias. Es posible crear una subclase de "UITextView" que sobreescriba el método "canPerformAction:withSender:" para devolver "NO" en las acciones que no deberían estar permitidas. Alternativamente, deshabilite completamente el menú del pasteboard.

Para Android, considere deshabilitar las operaciones del portapapeles a menos que sean estrictamente necesarias. Esto puede lograrse evitando que aparezcan los menús de copiar, pegar, cortar y contexto personalizado con el siguiente código:

```
edittext.setCustomSelectionActionModeCallback(new ActionMode.Callback() {

        public boolean onPrepareActionMode(ActionMode mode, Menu menu) {
            return false;
        }

        public void onDestroyActionMode(ActionMode mode) {
        }

        public boolean onCreateActionMode(ActionMode mode, Menu menu) {
            return false;
        }

        public boolean onActionItemClicked(ActionMode mode, MenuItem item) {
            return false;
        }
});
```
