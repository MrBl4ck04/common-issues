---
category: "PRV"
cvss: "2.4"
---
### Acceso de Solo Lectura al BIOS Permitido
El sistema{s||} afectado allow{s||} acceso de solo lectura al BIOS. Aunque modificar cualquier configuración requería el uso de una contraseña, se puede obtener una gran cantidad de información relacionada con el equipo{s||}, incluidas las versiones de firmware y el hardware instalado.

{==OPTION==} También fue posible seleccionar dispositivos de arranque alternativos sin ingresar una contraseña (véase la sección {==XREFAlternateBoot==}).
#### Impacto: Bajo
Se expone información innecesaria del sistema.
#### Probabilidad: Medio
El acceso al BIOS es una actividad sencilla y rutinaria cuando se requiere información sobre un sistema informático físicamente accesible. El proceso para acceder al BIOS en la mayoría de los dispositivos es generalmente uniforme, requiriendo únicamente presionar una tecla como F10, y está bien documentado.
#### Recomendación
Se recomienda requerir una contraseña para acceder al BIOS, si el equipo{s||} lo soporta. {==OPTION==} Configurar el equipo{s||} para requerir una contraseña al arrancar desde dispositivos alternativos. Si esto no es posible, revisar la información expuesta y realizar una evaluación de riesgos para determinar la aceptabilidad de esta fuga de información. Tenga en cuenta que, en la mayoría de los casos, gran parte de esta información puede obtenerse mediante la inspección física del hardware del equipo.
