---
category: "ATH"
cvss: "2.4"
---
### Clave Precompartida Débil en la Red Inalámbrica
La inspección de la configuración del dispositivo de muestra {==DEVICETYPE==} "{==DEVICENAME==}" indicó que la clave precompartida (PSK), utilizada para proteger la comunicación inalámbrica entre el router y el portátil del usuario designado, era relativamente débil. {==OPTION==} La clave era {==REASON_CONSIDERED_WEAK==}, como se muestra a continuación:

{==MASKED_KEY==}
#### Impacto: Medio
Esta contraseña podría ser comprometida mediante adivinación manual o un ataque de fuerza bruta dirigido.
#### Probabilidad: Bajo
Un atacante necesitaría estar motivado para atacar la red inalámbrica expuesta por este dispositivo. {==OPTION==} Dada la naturaleza del trabajo de {==CLIENTNAME==}, un atacante estaría interesado en obtener acceso. {==OPTION==} Como el SSID está directamente basado en el nombre de la organización, es más probable que un atacante lo adivine.
#### Recomendación
{==OPTION==} Se recomienda evaluar si es posible migrar de un entorno de clave precompartida a WPA2-Enterprise y, de ser así, migrar al personal a un servicio basado en WPA2-Enterprise que utilice cuentas individuales para cada usuario.

Se recomienda utilizar una clave precompartida compleja que cumpla con la política de seguridad de {==CLIENTNAME==} y garantizar que se cambie periódicamente para que el personal que abandone la organización no conserve el acceso. {==OPTION==} La discusión con el personal relevante indicó que generalmente se utilizan claves complejas generadas aleatoriamente.
