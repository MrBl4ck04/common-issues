---
category: "MOB-PLF"
cvss: "N/A"
---
### Endurecimiento Potencialmente Insuficiente del WebView
Se observó que la aplicación móvil{s were||was} utilizando el componente WebView para procesar páginas web. El análisis del código fuente reveló que las siguientes características podrían ser innecesarias, ampliando la superficie de ataque de la aplicación{s||}:

 * {==OPTION JavaScript is enabled==}
 * {==OPTION Support for plugins is enabled==}
 * {==OPTION File system access is enabled==}
 * {==OPTION OTHER_ISSUES==}
#### Impacto: Medio
La falta de medidas de seguridad en el WebView podría permitir a un atacante explotar vulnerabilidades adicionales, {==OPTION==}como ataques de cross-site scripting en páginas web renderizadas o acceso a contenido sensible del dispositivo.
#### Probabilidad: Bajo
Un atacante necesitaría estar muy motivado y tener un alto nivel de habilidad para explotar alguna de estas configuraciones incorrectas. Además, se tendrían que cumplir ciertas condiciones para que fuera explotable. {==OPTION==}Durante las pruebas, estas configuraciones no parecieron estar en uso.
#### Recomendación
{==OPTION==}Si JavaScript no es necesario, se recomienda deshabilitarlo utilizando el siguiente código:

```webview.getWebSettings().setJavaScriptEnabled(false);```

{==OPTION==}El soporte de plugins del navegador puede deshabilitarse con el siguiente código:

```webView.getWebSettings().setPluginState(WebSettings.PluginState.OFF);```

{==OPTION==}El acceso a archivos locales puede deshabilitarse con el siguiente código:

```webview.getWebSettings().setAllowFileAccess(false);```

Para más información, consulte la siguiente URL:

[https://developer.android.com/reference/android/webkit/WebSettings]()
