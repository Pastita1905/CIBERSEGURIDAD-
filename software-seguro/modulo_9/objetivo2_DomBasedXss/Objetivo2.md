# DOM-Based XSS y por qué es invisible para WAF/IPS

## Repaso rápido de los tipos de XSS

- **XSS Reflejado:** el payload va en la petición al servidor y el servidor lo devuelve en la respuesta HTML.
- **XSS Almacenado:** el payload se guarda en la base del servidor (un comentario, por ejemplo) y se sirve a todos los que ven esa página.
- **DOM-Based XSS:** el payload **nunca necesita llegar al servidor**. La vulnerabilidad está enteramente en el JavaScript del lado del cliente, que toma un dato controlable por el usuario y lo escribe de forma insegura en la página.

## Por qué los WAF e IPS no lo detectan

Un WAF (firewall de aplicaciones) o un IPS inspeccionan el **tráfico que pasa por el servidor**: miran las peticiones HTTP que llegan y a veces las respuestas que salen. Funcionan buscando payloads sospechosos en ese tráfico.

El DOM-Based XSS se les escapa por un detalle clave de cómo funcionan los navegadores: **la parte de la URL que va después del `#` (el fragmento o `hash`) no se envía al servidor.** El navegador la usa solo del lado del cliente. Entonces, si el payload viaja en el fragmento:

```
https://sitio.com/pagina#<img src=x onerror=alert(1)>
```

el servidor **nunca ve** ese `<img src=x onerror=...>`, porque el navegador le manda solo `https://sitio.com/pagina`. Como el payload no pasa por el servidor, no pasa por el WAF ni por el IPS, y no hay nada que esas herramientas puedan inspeccionar o bloquear. La ejecución ocurre enteramente dentro del navegador de la víctima.

## Cómo ocurre exactamente

El problema está en que el JavaScript de la página lee una fuente controlable por el usuario (una **source**) y la pasa a una función peligrosa que la interpreta como HTML o como código (un **sink**), sin sanitizarla.

Fuentes típicas: `location.hash`, `location.search`, `location.href`, `document.referrer`.
Sinks peligrosos: `element.innerHTML`, `document.write()`, `eval()`, `insertAdjacentHTML()`.

Un ejemplo clásico de código vulnerable:

```javascript
// toma lo que viene después del # y lo mete tal cual en la página
let seccion = location.hash.substring(1);
document.getElementById('contenido').innerHTML = seccion;
```

Si la víctima entra a `https://sitio.com/pagina#<img src=x onerror=alert(document.domain)>`, el JavaScript toma el contenido del hash y lo inyecta con `innerHTML`. El navegador renderiza ese `<img>`, falla la carga, dispara el `onerror` y ejecuta el código. Todo del lado del cliente, sin que el servidor se entere.

## Cómo se mitiga

- **No usar sinks peligrosos** con datos del usuario. En vez de `innerHTML`, usar `textContent`, que trata todo como texto.
- Si hay que insertar HTML sí o sí, sanitizarlo en el cliente con una librería como DOMPurify.
- Evitar `eval()` y `document.write()`.
- Una **Content Security Policy** ayuda como red de contención.

Lo importante es que, como la defensa perimetral (WAF/IPS) no ve este ataque, la única protección real es escribir el JavaScript del cliente de forma segura.
