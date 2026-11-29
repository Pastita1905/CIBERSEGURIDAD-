# Cuándo falla sqlmap y un atacante manual no

sqlmap es la herramienta de explotación de SQL Injection más potente que hay, pero depender solo de ella es un error. Automatiza patrones, y cuando la situación se sale de esos patrones, falla, mientras que una persona manipulando la petición en Burp sí puede explotar la falla. Enumero dos escenarios reales.

## 1. Flujos con varios pasos o estado previo (lógica multi-step)

sqlmap trabaja muy bien sobre un parámetro aislado en una petición, pero le cuesta cuando la inyección está en el medio de un **flujo de varios pasos** que requiere estado. Por ejemplo:

- La inyección está en el paso 3 de un checkout, y para llegar a ese paso hay que haber agregado un producto al carrito y completado los pasos 1 y 2, cada uno con tokens que cambian.
- El valor inyectable primero se guarda (por ejemplo en el perfil) y recién se usa en una consulta en otra pantalla distinta (second-order injection / inyección de segundo orden). El dato "vuelve" en otra petición que sqlmap no está mirando.
- Cada petición necesita un token anti-CSRF nuevo o un valor que depende de la respuesta anterior.

En estos casos sqlmap manda su payload de forma aislada y rompe el flujo, así que nunca llega a disparar la inyección. Un atacante manual entiende el flujo, replica los pasos previos y coloca el payload en el punto justo. (sqlmap tiene opciones como `--csrf-token` o second-order, pero cuando la secuencia es compleja se vuelve inmanejable.)

## 2. Formatos o protecciones no estándar que requieren preparar el payload

sqlmap asume que el parámetro va "crudo" en la petición. Pero hoy muchas aplicaciones envuelven o transforman los datos de formas que sqlmap no entiende de fábrica:

- El parámetro vulnerable viaja dentro de un **JSON anidado**, en **Base64**, cifrado, serializado, o firmado con un hash que hay que recalcular.
- Hay un **WAF** que bloquea los payloads típicos de sqlmap y necesita evasiones específicas (comentarios, codificaciones raras, cambiar la estructura de la query) que se arman a mano según cómo reacciona el filtro.
- El valor va en una cabecera poco común o en una parte de la petición que sqlmap no toca por defecto.

Por ejemplo, si la aplicación recibe `{"user": "BASE64(valor)"}`, sqlmap mete su payload directo y rompe el formato, entonces el backend lo descarta antes de llegar a la query. Un pentester manual codifica el payload en Base64 primero, lo arma dentro del JSON, lo manda por Repeater y observa el comportamiento; ajustando a mano logra la inyección. (sqlmap permite tampers y scripts, pero hay casos donde la transformación es tan específica que preparar la petición a mano es más efectivo.)

## Conclusión

En conclusion sqlmap sirve para lo repetitivo y conocido, lo que se puede presentar en la mayoria de sistemas. Cuando la inyección depende de un flujo, de un formato particular o de evadir un filtro a medida, hace falta intervencion humana, de un pentester, para entender e intentar romper la logica dle negocio. La herramienta es un acelerador, no un reemplazo del entendimiento manual.
