---
category: "APP-CNF"
cvss: "3.1"
report_on_external_network_test: true
---
### Política de Seguridad de Contenido Demasiado Permisiva
Se observó que la Política de Seguridad de Contenido (CSP) del sitio web afectado{s||} es demasiado permisiva. Las debilidades en la{==s==} configuración{==es==} actual{==es==} son:

{==URLs==}
 * {==OPTION unsafe-inline==} Se permiten scripts inline arbitrarios (véase la sección {==XREF XSS==})
 * {==OPTION unsafe-eval==} Se permite el uso de funciones JavaScript inseguras como "eval" y "setTimeout"
 * {==OPTION dangerous script-src==} Varios dominios incluidos en la directiva "script-src" alojan versiones de bibliotecas JavaScript conocidas por ser vulnerables a cross-site scripting basado en DOM, lo que permite eludir la CSP
 * {==OPTION missing 'frame-ancestors'==} Las páginas del sitio web pueden ser embebidas en otros sitios web, lo que permite ataques como clickjacking  {==Check for the directive manually as it is not reported by CSP evaluators such as [https://csp-evaluator.withgoogle.com]()==}
 * {==Other misconfigurations==}

El encabezado{s are|| is} de la política de seguridad de contenido se muestra{==n==} a continuación:

{==CSPs with misconfigurations in bold==}

Para más información sobre las políticas de seguridad de contenido, consulte la siguiente URL:

[https://developer.mozilla.org/en-US/docs/Web/HTTP/CSP]()
#### Impacto: Medio
El sitio web no utiliza todas las protecciones disponibles ofrecidas por el encabezado CSP y, por lo tanto, es más vulnerable a ataques de cross-site scripting (véase la sección {==XREF XSS==}). {==OPTION dangerous script-src==} Un atacante podría potencialmente importar una biblioteca JavaScript vulnerable alojada en uno de los sitios listados en la directiva "script-src" y explotar una vulnerabilidad de cross-site scripting para eludir la CSP por completo.
#### Probabilidad: Bajo
Un atacante necesitaría explotar un fallo existente en el sitio web para aprovechar {estas configuraciones||esta configuración}. {==OPTION==}Durante las pruebas no se identificaron vulnerabilidades de cross-site scripting.
#### Recomendación
Se recomienda considerar el endurecimiento de la{==s==} configuración{==es==} CSP actual{==es==}. Si es posible, eliminar las directivas {=="unsafe-inline" y "unsafe-eval"==} {==y limitar el número de dominios autorizados para cargar scripts en el sitio web==}. {==OPTION missing frame-ancestors==} Utilice la directiva "frame-ancestors" para prevenir ataques de clickjacking {==OPTION X-Frame-Options header is present==} y elimine el encabezado "X-Frame-Options" de las respuestas HTTP, ya que este encabezado está obsoleto. Para más información, consulte la URL anterior.
