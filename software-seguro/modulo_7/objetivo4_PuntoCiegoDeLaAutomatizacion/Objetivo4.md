# La lógica de negocio: el punto ciego de la automatización

Herramientas como Nessus, Acunetix o el escáner activo de Burp Suite son muy buenas encontrando fallas **técnicas y repetibles**: un XSS, una SQLi, una cabecera mal configurada, una versión vieja con CVE. Pero cuando se trata de fallas de **lógica de negocio** suelen fallar rotundamente por lo siguiente:

## Por qué la automatización no ve estas fallas

Un escáner funciona reconociendo **patrones conocidos**. Para detectar un XSS manda una comilla o un script y mira si se refleja, para un SQLi manda una comilla y busca un error de base de datos. Son fallas que tienen una "firma" reconocible y que no dependen de para qué sirve la aplicación.

La lógica de negocio es distinta porque **depende del propósito de cada aplicación en particular**. El escáner no sabe que un carrito no debería aceptar cantidades negativas, ni que un cupón es de un solo uso, ni que un usuario común no debería poder aprobar su propio préstamo, ni que no se puede pedir un reintegro dos veces por la misma compra. Esas reglas no están escritas en ningún estándar: son las reglas de ese negocio. El escáner ve que la petición "funciona" (devuelve 200 OK) y la da por buena, porque técnicamente no hay ningún error pero sucede algo que no deberia permitirse. 

Es decir las herramientas detectan errores tecnicos y que se pueden presentar de la misma forma en muchos sistemas. Pero por otro lado no pueden detectar errores logicos propios del negocio ya que tecnicamente dan resultados correctos por parte del servidor.

## Por qué la auditoría manual es indispensable

Encontrar estas fallas requiere **entender cómo funciona la aplicación y qué se supone que tiene que respetar**, y después pensar cómo abusar de esas reglas. Eso implica:

- Mapear los flujos (registro, compra, pago, reintegro) y preguntarse "¿qué pasa si hago los pasos en otro orden?", "¿qué pasa si me salteo uno?", "¿qué pasa si lo repito?".
- Probar manipular valores que la aplicación asume fijos (precios, roles, estados, IDs de otros usuarios).
- Combinar funcionalidades de formas que el desarrollador no previó.

Todo esto necesita criterio, contexto y creatividad humana. Un escáner no se le ocurre "¿y si cambio la cantidad a negativo para que me devuelva plata?", porque eso no es un patrón de ataque genérico, es una idea que surge de entender ese negocio puntual.

Por eso, en la fase de lógica de negocio, la herramienta más importante es el pentester pensando, y las automáticas quedan como apoyo para el resto.
