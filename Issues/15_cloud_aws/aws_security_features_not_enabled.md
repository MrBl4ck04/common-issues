---
category: CNF
cvss: TBA
---
### Características de Seguridad de AWS No Habilitadas
La inspección de la cuenta de AWS indicó que varios servicios de AWS diseñados para reforzar el entorno, identificar debilidades de seguridad, recopilar registros y recibir alertas sobre posibles incidentes no deseados no han sido configurados. Se proporcionan más detalles en las subsecciones a continuación.

{==NOTE: Every Subsection below is an OPTION and MAY require heavy modifications. Always review these services accordingly and discuss them with the customer as they may be doing stuff differently and not see the value in them (especially Macie/GuardDuty) and may have reviewed them and not require them as they incur costs==}

{==CloudTrail==}
{==OPTION1==} Aunque CloudTrail está configurado para la cuenta principal {==XREF==}, no está configurado siguiendo las mejores prácticas de seguridad para garantizar un registro y monitoreo suficientes del entorno (véase la sección {==XREF_AWS_Insufficient_Logging_and_Monitoring==}).

{==Trusted Advisor==}
Aunque AWS Trusted Advisor se utilizaba para validar la postura de seguridad del entorno, varias acciones recomendadas pueden no haber sido ejecutadas{==, incluida la rotación de claves de acceso IAM (véase la sección {==XREF==})==}:

{==SCREENSHOT==}

{==Inspector==}
Amazon Inspector no parecía estar en uso. Inspector evalúa automáticamente las aplicaciones y servicios de Amazon en busca de configuraciones incorrectas, vulnerabilidades o controles de seguridad faltantes.

{==Macie==}
{==OPTION: If they use S3 with possibility of PII leakage==} Amazon Macie no estaba configurado. Macie es un servicio administrado de seguridad y privacidad de datos de AWS que tiene como objetivo identificar y alertar sobre cualquier exposición de datos sensibles que afecte a los buckets S3.

{==GuardDuty==}
Amazon GuardDuty no estaba habilitado. GuardDuty es un servicio de detección de amenazas que funciona de manera similar a un IDS, monitoreando continuamente las actividades de red y API con el objetivo de identificar actividades maliciosas y eventos de seguridad.

{==WAF & Shield==}
La inspección del panel de Amazon WAF indicó que no ha sido configurado para todos los servicios relevantes que se ejecutan en el entorno, como los API Gateways que sirven las funciones lambda.
#### Impacto: Medio
{==OPTION==} Las configuraciones incorrectas, vulnerabilidades y exposiciones de datos sin detectar ampliarían la superficie de ataque y podrían dar lugar a debilidades de seguridad que podrían ser explotadas por atacantes. {==OPTION==} Un monitoreo, alertas y respuesta automatizada a incidentes insuficientes podrían resultar en que los incidentes de seguridad no sean identificados ni atendidos de manera oportuna. {==OPTION==} La falta de protección WAF en las aplicaciones web facilitaría a los atacantes la búsqueda de vulnerabilidades que las afecten.
#### Probabilidad: Bajo
Es probable que las configuraciones incorrectas, la exposición de datos y otras vulnerabilidades no sean identificadas de manera oportuna, especialmente si no se realizan evaluaciones de seguridad con regularidad. El monitoreo y las alertas insuficientes solo representarían un problema si ocurriera un incidente de seguridad.
#### Recomendación
{==OPTION==} Se recomienda revisar y configurar las características de seguridad de AWS mencionadas anteriormente para aumentar la cobertura de seguridad, con especial énfasis en mejorar el registro y las alertas mediante el uso de CloudTrail y CloudWatch, tal como se analiza en la sección {==XREF==}. Asegúrese además de que la información proveniente de estas características de seguridad sea monitoreada, revisada y gestionada de manera regular.

Tenga en cuenta que muchas de estas características de seguridad generan costos adicionales. Se recomienda que la organización revise periódicamente estos modelos mediante una evaluación de riesgos y un análisis de costo-beneficio para determinar si los controles de seguridad actuales son suficientes, o si las mejoras de seguridad adicionales ofrecidas por los servicios de pago adicionales justifican el incremento respectivo en los costos.
