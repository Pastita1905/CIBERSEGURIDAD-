# CVE y CWE

Cuando arranqué con esto los confundía bastante, porque los dos son "códigos de vulnerabilidades". La diferencia está en que uno habla de **un caso concreto** y el otro de **un tipo de error**.

## ¿Qué es un CVE?

CVE (Common Vulnerabilities and Exposures) es un identificador único que se le asigna a una vulnerabilidad específica en un producto o versión concreta. Tiene el formato `CVE-AÑO-NÚMERO`, por ejemplo `CVE-2021-44228`, que es Log4Shell en Apache Log4j.

Cada CVE dice algo así como: "en este software, en estas versiones, existe esta falla puntual". Sirve para que todo el mundo (fabricantes, investigadores, equipos de seguridad, herramientas) hable de lo mismo usando el mismo nombre.
## ¿Qué es CWE?

CWE (Common Weakness Enumeration) es un catálogo que clasifica **tipos de debilidades** en el software, sin importar en qué producto aparezcan. Por ejemplo:

- `CWE-79`: Cross-Site Scripting (neutralización incorrecta de la entrada al generar una página web)
- `CWE-89`: SQL Injection
- `CWE-22`: Path Traversal
- `CWE-352`: CSRF

## La diferencia

La forma en que lo entendí: **el CWE es el tipo de error y el CVE es una aparición real de ese error en un producto**. Un mismo CWE puede tener miles de CVEs asociados. Por ejemplo, hay muchísimos CVEs distintos que son todos SQL Injection, o sea, todos se clasifican como CWE-89.

En un reporte esto es útil: si encuentro un SQLi en la aplicación de un cliente, probablemente no tenga CVE (porque es su código propio), pero sí lo puedo clasificar como CWE-89 para que el equipo de desarrollo sepa qué tipo de falla es y busque cómo corregirla.

## ¿Quién asigna los CVE?

Los asignan las **CNAs (CVE Numbering Authorities)**. El programa CVE lo opera MITRE con financiamiento de CISA (la agencia de ciberseguridad de EE.UU.), y MITRE funciona como CNA raíz. Por debajo hay cientos de CNAs autorizadas, que en general son:

- Fabricantes de software que asignan CVEs a sus propios productos (Microsoft, Google, Apple, Oracle, Red Hat, etc.).
- Plataformas y proyectos como GitHub, que asigna CVEs para proyectos open source alojados ahí.
- CERTs nacionales y empresas de investigación de seguridad.

## ¿Dónde se consultan?

- **cve.org**: el sitio oficial del programa CVE.
- **NVD (nvd.nist.gov)**: la National Vulnerability Database del NIST, que toma los CVE y les agrega información extra como el puntaje CVSS, los CWE asociados y los productos afectados (CPE).
- También se puede consultar el catálogo **KEV de CISA** para ver cuáles se están explotando activamente.

## Herramientas que detectan vulnerabilidades con CVE

- **Nessus** (Tenable): escáner de vulnerabilidades de infraestructura, detecta versiones de servicios con CVEs conocidos.
- **OpenVAS / Greenbone**: la alternativa open source a Nessus.
- **Nuclei**: escáner basado en templates, muchos de ellos escritos para CVEs específicos.
- **Trivy** y **OWASP Dependency-Check**: analizan dependencias e imágenes de contenedores y avisan si alguna librería tiene CVEs.
- **Snyk**: parecido, enfocado en dependencias del código.
