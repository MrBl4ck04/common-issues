---
category: "UPD"
cvss: "TBC"
---
### Versiones Desactualizadas de VMware ESXi
El sistema afectado{s||} {ejecutaba||ejecutaban} una versión desactualizada del hipervisor VMware ESXi. Al momento de redactar este informe, la última compilación de ESXi 5.0 es {==BUILD==}, correspondiente a la versión "{==NAME==}". La última compilación de ESXi 5.1 es {==BUILD==}, correspondiente a la versión "{==NAME==}". Tenga en cuenta que ESXi {==5.5==} {==NAME==} ({==BUILD==}) también está disponible. {==Véase [https://kb.vmware.com/s/article/2143832]() para obtener más información sobre las versiones de ESXi.==}

{==HOSTS==}
#### Impacto: Alto
Se han reportado varias vulnerabilidades de seguridad en la{||s} versión{es de ESXi indicada||es de ESXi} anteriormente, las cuales podrían conducir al compromiso de las máquinas virtuales invitadas o del propio hipervisor{||es}, o podrían utilizarse para provocar una denegación de servicio.
#### Probabilidad: Medio
Las vulnerabilidades reportadas en las versiones anteriores están bien documentadas. Dado que los servidores indicados son críticos para las operaciones, es más probable que sean activamente atacados en un ataque interno.
#### Recomendación
Se recomienda probar y actualizar a la última versión de ESXi. Asimismo, se recomienda revisar los procesos de gestión de parches para asegurarse de que los hosts del hipervisor sean parcheados y actualizados de manera oportuna. vCenter Update Manager (VUM), que puede estar incluido con la licencia de vCenter actual, podría utilizarse para automatizar este proceso. Puede encontrarse información adicional sobre VUM en la siguiente URL:

[https://www.vmware.com/support/pubs/vum_pubs.html]()
