# Por qué filtrar la etiqueta &lt;script&gt; no frena el XSS

## El escenario

Un desarrollador inexperto intenta bloquear XSS con un filtro que elimina automáticamente las etiquetas `<script>` y `</script>` de los comentarios de los usuarios. Explico por qué esa defensa es inútil y doy dos payloads que ejecutan código sin usar `<script>`.

## Por qué la defensa es inútil

El error es pensar que el XSS **necesita** la etiqueta `<script>`. En realidad, JavaScript se puede ejecutar en un montón de contextos del HTML que no tienen nada que ver con esa etiqueta: los **manejadores de eventos** (`onerror`, `onload`, `onmouseover`, etc.) y ciertos esquemas de URL ejecutan código igual. Filtrar solo `<script>` deja todas esas otras puertas abiertas.

Además, un filtro que "elimina" el texto `<script>` suele ser fácil de evadir, porque se puede reconstruir la palabra prohibida:

- Si el filtro hace **una sola pasada** y borra `<script>`, le puedo mandar `<scr<script>ipt>`. Cuando elimina el `<script>` del medio, los pedazos que quedan a los costados se **juntan** y forman `<script>` de nuevo.
- Variaciones de mayúsculas (`<ScRiPt>`), espacios o saltos de línea raros dentro de la etiqueta, según lo estricto que sea el filtro.

O sea, el enfoque de "buscar y borrar la cosa mala" (blacklist) casi siempre se puede esquivar, porque hay infinitas formas de escribir o reconstruir lo mismo.

## Dos payloads sin usar &lt;script&gt;

**1. Con una imagen rota y el evento onerror:**

```html
<img src=x onerror=alert(document.domain)>
```

El navegador intenta cargar una imagen desde `src=x`, que no existe, falla, y al fallar dispara el código del atributo `onerror`. No hay ninguna etiqueta `<script>`, así que el filtro no lo toca. (En un ataque real, en vez de un `alert` iría código para robar la sesión o hacer acciones en nombre de la víctima; el `alert` se usa solo como prueba de concepto de que se ejecuta JS.)

**2. Con un SVG y el evento onload:**

```html
<svg onload=alert(document.domain)>
```

Cuando el navegador renderiza el SVG, dispara el `onload` y ejecuta el código. Tampoco usa `<script>`.

Hay muchísimos más (`<body onpageshow=...>`, `<iframe src=javascript:...>`, `<input onfocus=... autofocus>`, etc.), pero con estos dos ya se ve el punto.

## La conclusión

Filtrar etiquetas específicas no sirve porque el XSS no depende de una etiqueta puntual, sino de que el input del usuario termine interpretándose como parte del HTML/JS de la página. La defensa correcta no es "borrar lo malo", sino **codificar la salida según el contexto** (output encoding) para que todo lo que escriba el usuario se muestre como texto y nunca como código, idealmente acompañado de una Content Security Policy. Eso lo desarrollo en el objetivo de mitigación.
