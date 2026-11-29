# XSS vs CSRF

Los dos ataques involucran al navegador de la víctima y los dos buscan afectar su cuenta, pero sus mecánicas son opuestas.

## La diferencia fundamental

- **XSS** es una falla de **inyección de código**: el atacante logra ejecutar **su propio JavaScript dentro del navegador de la víctima**, en el contexto del sitio vulnerable. El problema es que el sitio confía en un dato que termina interpretándose como código.
- **CSRF** no inyecta ni ejecuta código en el sitio víctima. Es un abuso de confianza: el atacante hace que el navegador de la víctima **envíe una petición legítima pero no deseada** a un sitio donde está logueada, aprovechando que las cookies se mandan solas. El problema es que el sitio confía en que, si llega la cookie de sesión, la acción la pidió el usuario.

Dicho corto: **en XSS el atacante ejecuta código en el sitio; en CSRF el atacante hace que la víctima ejecute una acción en el sitio.** Uno inyecta código, el otro falsifica una petición.

## Comparación lado a lado

| | XSS | CSRF |
|---|---|---|
| Tipo de falla | Inyección de código (cliente) | Falsificación de petición / abuso de confianza |
| Qué hace el atacante | Ejecuta su JS en el navegador de la víctima | Fuerza una petición hacia un sitio donde la víctima está logueada |
| ¿Ejecuta código en el sitio? | Sí | No |
| ¿El atacante ve la respuesta? | Sí (su código puede leerla) | No (ataque "a ciegas") |
| ¿Necesita que la víctima esté logueada? | No necesariamente | Sí, depende de la sesión activa |
| De qué confianza abusa | De la que el **usuario** tiene en el sitio | De la que el **sitio** tiene en el navegador de la víctima |
| Defensa principal | Output encoding + CSP | Tokens anti-CSRF + cookies SameSite |
| Alcance del daño | Muy amplio (robar sesión, keylogging, modificar la página, hacer acciones) | Limitado a acciones puntuales que permita la app |

## Un detalle importante

El XSS es **más poderoso** y, de hecho, **puede saltearse las defensas de CSRF**. Si un atacante tiene un XSS, su código corre dentro del sitio, así que puede leer el token anti-CSRF de la página y armar la petición con el token válido incluido. Por eso se dice que un XSS "mata" cualquier protección CSRF: una vez que ejecutás código adentro del contexto del sitio, las barreras pensadas para peticiones externas ya no aplican. Esto muestra por qué conviene priorizar la corrección del XSS y no confiar solo en las defensas CSRF.
