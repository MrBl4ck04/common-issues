---
category: "PRV"
cvss: "N/A"
---
### Cuentas de Administrador Global Compartidas
La mayoría de las cuentas en el portal de Azure son cuentas nominativas; sin embargo, {las múltiples cuentas listadas a continuación no parecen||la cuenta "XREF_ACCOUNT_NAME" no parece} estar asociadas con un individuo específico. {==OPTION==}{Estas cuentas tienen||Esta cuenta tiene} el rol de "Administrador Global" en el portal.
#### Impacto: Medio
Puede que no sea posible vincular las acciones realizadas por {estas cuentas||esta cuenta} a un individuo específico, lo que resulta en una falta de responsabilidad por los cambios realizados.
#### Probabilidad: Bajo
Pueden existir procesos internos de {==CLIENTNAME==} para controlar el acceso a {estas cuentas||esta cuenta}. {==OPTION-2FAEnabled==}El uso de autenticación de dos factores puede vincular las acciones a un individuo en {==CLIENTNAME==}.
#### Recomendación
Se recomienda revisar cada cuenta y, si no son necesarias, considerar deshabilitarlas o eliminarlas. Siempre que sea posible, asegurarse de que las cuentas estén vinculadas a un individuo. Revisar las políticas y procedimientos para garantizar que se realice una revisión periódica de los derechos de acceso, por ejemplo, una vez al año o cada 6 meses.
