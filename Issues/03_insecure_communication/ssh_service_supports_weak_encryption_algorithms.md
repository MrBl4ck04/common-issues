---
category: "{==APP-CRY/CRY==}"
cvss: "5.3"
generation:
  getIssueContext: |
    let issueContextMap = new Map();
    issueGeneration.nessus.helpers
      .getReportItemsForPluginIds("70658", "71049", "90317", "153953", "10882", "187315")
      .map((x) => ({
        ...x,
        cbc: x.reportItem.getAttribute("pluginID") === "70658",
        mac: x.reportItem.getAttribute("pluginID") === "71049",
        arcfour: x.reportItem.getAttribute("pluginID") === "90317",
        dhe: x.reportItem.getAttribute("pluginID") === "153953",
        v1: x.reportItem.getAttribute("pluginID") === "10882",
        terrapin: x.reportItem.getAttribute("pluginID") === "187315",
      }))
      .filter((x) => Object.values(x).some((x) => x === true))
      .forEach((x) => {
        if (issueContextMap.has(x.serviceName)) {
          Object.keys(issueContextMap.get(x.serviceName)).forEach(
            (key) =>
              (issueContextMap.get(x.serviceName)[key] =
                issueContextMap.get(x.serviceName)[key] || x[key])
          );
        } else {
          issueContextMap.set(x.serviceName, x);
        }
      });
    return [...issueContextMap.entries()]
      .map((x) => x[1])
      .sort((a, b) => a.serviceName.localeCompare(b.serviceName));
  getAffectedSystems: |
    return [...new Set(issueContext.map((x) => x.hostName))].sort((a, b) =>
      a.localeCompare(b)
    );
  getPlaceholderContent: |
    return [
      "| Service | CBC Ciphers | Weak MAC Algorithms | ArcFour | Weak DHE Keys | SSHv1 | Terrapin |",
      "| -- | -- | -- | -- | -- | -- | -- |",
      [
        ...issueContext.map(
          (x) =>
            `| ${x.serviceName} | ${x.cbc ? "X" : ""} | ${x.mac ? "X" : ""} | ${
              x.arcfour ? "X" : ""
            } | ${x.dhe ? "X" : ""} | ${x.v1 ? "X" : ""} | ${x.terrapin ? "X" : ""} |`
        ),
      ].join("\n"),
    ].join("\n");
---
### El Servicio SSH Admite Algoritmos de Cifrado Débiles
El servicio Secure Shell (SSH) disponible en el puerto TCP 22 del sistema afectado{s admite|| admite} conexiones realizadas mediante algoritmos de cifrado débiles.

{==PLACEHOLDER==}

| Service | CBC Ciphers | Weak MAC Algorithms | ArcFour | Weak DHE Keys | SSHv1 |
| HOSTNAME | | | | | |

{==OPTION==} Existen varias debilidades conocidas en los cifrados CBC que pueden permitir a un atacante recuperar datos en texto plano de las comunicaciones cifradas. El siguiente aviso proporciona más información sobre este problema:

[https://www.openssh.com/txt/cbc.adv]()

{==OPTION==} Los algoritmos MAC basados en MD5 o de 96 bits se consideran criptográficamente débiles.

{==OPTION==} El cifrado ArcFour (más conocido como RC4) tiene varias debilidades criptográficas ampliamente publicadas.

{==OPTION==} Existen varias debilidades criptográficas en SSH versión 1, como se analiza en los siguientes artículos:

[https://www.kb.cert.org/vuls/id/13877]()
[https://www.kb.cert.org/vuls/id/315308]()
[https://www.kb.cert.org/vuls/id/684820]()

{==OPTION==} Existen varias debilidades documentadas asociadas al uso de módulos Diffie-Hellman pequeños. Para más información, consulte la siguiente URL:

[https://weakdh.org]()

{==OPTION==} Los servidores SSH que admiten ChaCha20-Poly1305 o algoritmos CBC con Encrypt-then-MAC pueden ser vulnerables al ataque "Terrapin" (CVE-2023-48795), que podría permitir a un atacante que realice un ataque de man-in-the-middle omitir las verificaciones de integridad y degradar la seguridad de la conexión. Puede encontrarse información adicional en la siguiente URL:

[https://terrapin-attack.com]()
#### Impacto: Medio
Un atacante podría descifrar comunicaciones, comandos y cualquier detalle de autenticación transmitido.
#### Probabilidad: Bajo
Esta vulnerabilidad sería muy difícil de explotar.
#### Recomendación
{==OPTION==} Se recomienda configurar el servidor SSH para que utilice únicamente conjuntos de cifrado seguros, empleando algoritmos y modos modernos como AES en modo GCM o CTR, de acuerdo con las mejores prácticas descritas en el siguiente artículo:

[https://infosec.mozilla.org/guidelines/openssh#modern-openssh-67]()

{==OPTION==} Se recomienda configurar el servidor para requerir el uso de SSHv2, que no se ve afectado por estas debilidades.

{==OPTION Linux==} Para la mayoría de las distribuciones Linux, el archivo de configuración predeterminado es "/etc/ssh/sshd_config", en el que la siguiente opción configurará el servicio para aceptar únicamente la versión 2:

```
Protocol 2
```

{==OPTION_WEAK_DHE==} Se recomienda aplicar el uso de Elliptic Curve DHE o generar claves DHE fuertes, como se describe en el siguiente artículo:

[https://weakdh.org/sysadmin.html#openssh]()

{==OPTION Cisco==} Para dispositivos Cisco, los siguientes comandos pueden utilizarse para fortalecer el servicio SSH:

```
ssh version 2
ssh cipher encryption high
ssh cipher integrity high
ssh key-exchange group dh-group14-sha1
```
