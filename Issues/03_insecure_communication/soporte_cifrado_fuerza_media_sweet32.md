---
category: "CRY"
cvss: "4.8"
---
### Soporte de Suites de Cifrado de Fuerza Media (SWEET32)
El servidor TLS/SSL acepta suites de cifrado de fuerza media que utilizan 3DES (Triple DES) en modo CBC, identificadas como `TLS_RSA_WITH_3DES_EDE_CBC_SHA` en TLS 1.0, 1.1 y 1.2. Esta configuración expone al sistema a la vulnerabilidad SWEET32, que permite a un atacante realizar ataques de colisión contra bloques de 64 bits, pudiendo recuperar información sensible de la sesión cifrada bajo ciertas condiciones.

{==Evidencia del escaneo mostrando las suites de cifrado 3DES soportadas==}
#### Impacto: Medio
Si bien la explotación requiere un volumen significativo de tráfico y capacidad de interceptación de la comunicación, un atacante podría recuperar información de la sesión TLS, comprometiendo la confidencialidad de datos transmitidos entre el cliente y el servidor. Esto incluye credenciales, cookies de sesión o cualquier información sensible que viaje cifrada bajo estas suites.
#### Probabilidad: Medio
Las suites afectadas son compatibles con navegadores y clientes antiguos, por lo que la probabilidad de que se explote esta vulnerabilidad depende del tráfico y de la capacidad del atacante de realizar un ataque activo de colisión. El riesgo sigue siendo relevante debido a que TLS 1.0 y 1.1 también pueden estar soportados.
#### Recomendación
Se recomienda deshabilitar las suites de cifrado que utilizan 3DES (Triple DES) y cualquier otra suite de fuerza media en la configuración TLS del servidor, forzando el uso de suites modernas y seguras como AES-GCM con claves de 128 o 256 bits. Además, se sugiere deshabilitar TLS 1.0 y 1.1, manteniendo únicamente TLS 1.2 y TLS 1.3 para garantizar comunicaciones seguras.

La siguiente URL puede utilizarse para generar la configuración recomendada de TLS para varios servidores web: [https://ssl-config.mozilla.org]()
