# Mitigar XSS en dos capas: Output Encoding + CSP

## Capa 1 — Output Encoding (codificación de salida), a nivel de código

Esta es la defensa principal y la que ataca la causa raíz. El XSS pasa cuando un dato del usuario se interpreta como código en vez de como texto. El output encoding se asegura de que, **en el momento de mostrar el dato en la página**, los caracteres especiales se conviertan a su versión "inofensiva", para que el navegador los muestre como texto y no los ejecute.

Por ejemplo, al codificar para HTML:

- `<` se convierte en `&lt;`
- `>` se convierte en `&gt;`
- `"` se convierte en `&quot;`
- `&` se convierte en `&amp;`

Entonces, si un atacante manda `<img src=x onerror=alert(1)>`, al mostrarse queda `&lt;img src=x onerror=alert(1)&gt;`, que el navegador pinta literalmente como ese texto en pantalla, sin crear ninguna etiqueta ni ejecutar nada.

Dos cosas importantes:

1. **Se codifica en la salida, no en la entrada.** El dato se guarda tal cual vino y se codifica recién cuando se renderiza. Así el mismo dato se puede mostrar bien en distintos contextos.
2. **La codificación depende del contexto.** No es lo mismo meter el dato dentro del cuerpo HTML, dentro de un atributo, dentro de un `<script>`, o dentro de una URL; cada contexto tiene su codificación. Insertar en un contexto JavaScript o en un atributo mal escapado puede ejecutar código aunque hayas codificado para HTML.

En la práctica esto no se hace a mano: los frameworks modernos (React, Angular, los motores de plantillas como Thymeleaf, Razor, Jinja con autoescape) codifican la salida automáticamente. El trabajo del desarrollador es no desactivar esa protección (evitar cosas como `dangerouslySetInnerHTML`, `| safe`, `innerHTML`).

## Capa 2 — Content Security Policy (CSP), a nivel de cabeceras HTTP

La CSP es una cabecera HTTP que le dice al navegador **de dónde puede cargar y ejecutar recursos** (scripts, estilos, imágenes). Funciona como una segunda línea: si por un error se cuela una inyección, la CSP puede impedir que ese código llegue a ejecutarse.

Ejemplo de cabecera:

```
Content-Security-Policy: default-src 'self'; script-src 'self'
```

Con `script-src 'self'`, el navegador solo ejecuta scripts que vengan del propio dominio. Eso bloquea:

- **Scripts inline:** un `<script>alert(1)</script>` o un `onerror=alert(1)` inyectado no se ejecuta, porque no viene de un archivo del dominio permitido (salvo que se usen nonces o hashes explícitos).
- **Scripts de dominios externos:** aunque el atacante logre inyectar `<script src=https://atacante.com/malo.js>`, el navegador no lo carga porque ese dominio no está en la lista.

Para que sea efectiva, la CSP tiene que evitar `'unsafe-inline'` y `'unsafe-eval'`, que son justamente lo que abre la puerta al XSS. Se pueden usar **nonces** (un valor aleatorio por request que marca los scripts legítimos) para permitir solo los scripts propios.

## Por qué las dos juntas

La capa 1 **evita** que la inyección ocurra, atacando el origen del problema. La 2 **limita el impacto** si algo falla (un escape que faltó, una librería con un bug, un DOM XSS). Ninguna es perfecta sola: el encoding puede tener un hueco en algún contexto, y la CSP mal configurada se puede bypassear. Pero combinadas, para que un XSS funcione tendrían que fallar las dos al mismo tiempo, y eso es mucho más difícil. 

