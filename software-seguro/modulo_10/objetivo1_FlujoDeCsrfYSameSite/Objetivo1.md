# Flujo de un ataque CSRF y la mitigación con SameSite

## Qué es un CSRF

CSRF (Cross-Site Request Forgery) es un ataque donde se engaña al navegador de la víctima para que **haga una petición a un sitio donde ya está logueada, sin que ella lo quiera**. El atacante no roba la sesión ni ve la respuesta: simplemente logra que la víctima ejecute una acción (cambiar su mail, transferir plata, cambiar la contraseña) aprovechando que su sesión está abierta.

## El flujo exacto de un ataque exitoso

1. **La víctima está logueada** en el sitio legítimo, por ejemplo su banco (`banco.com`). Tiene una cookie de sesión válida en el navegador.
2. **El atacante prepara una página maliciosa** en otro dominio (`sitio-malo.com`). Esa página contiene código que dispara automáticamente una petición hacia `banco.com` con la acción que el atacante quiere. Por ejemplo, un formulario que se auto-envía:

   ```html
   <form action="https://banco.com/transferir" method="POST" id="f">
     <input type="hidden" name="destino" value="cuenta_atacante">
     <input type="hidden" name="monto" value="100000">
   </form>
   <script>document.getElementById('f').submit();</script>
   ```

3. **El atacante hace que la víctima entre a esa página:** le manda un link por mail, lo esconde en un banner, en un posteo, etc. La víctima solo tiene que abrirla estando logueada en el banco.
4. **El navegador hace la petición a `banco.com`** y acá está el punto central: **el navegador adjunta automáticamente las cookies de `banco.com`**, incluida la de sesión, porque así funcionan las cookies (se mandan en toda petición al dominio al que pertenecen, sin importar desde qué página se originó la petición).
5. **El servidor del banco recibe la petición con una cookie de sesión válida**, no tiene forma de distinguir que la orden no la dio la víctima conscientemente, y **ejecuta la transferencia.**

## Por qué ocurre este fallo

La raíz del problema es ese comportamiento automático del navegador: manda las cookies del dominio destino en **cualquier** petición hacia ese dominio, aunque la haya originado un sitio de un tercero. La aplicación confía en que "si viene la cookie de sesión, lo pidió el usuario", y esa suposición es la que se rompe. El servidor no verifica que la petición **se haya originado desde su propia aplicación**.

## Cómo mitiga el atributo SameSite

`SameSite` es un atributo de la cookie que le dice al navegador **cuándo tiene permitido mandar esa cookie en peticiones que vienen de otro sitio** (cross-site). Justamente corta el mecanismo que hace posible el CSRF.

- **`SameSite=Strict`:** el navegador **nunca** manda la cookie si la petición se origina desde otro dominio. En el ejemplo, la petición desde `sitio-malo.com` hacia `banco.com` iría **sin la cookie de sesión**, así que el banco la ve como no autenticada y la rechaza. Es lo más seguro, pero tiene un costo de usabilidad: si entro a `banco.com` desde un link en otro sitio, tampoco se manda la cookie y aparezco deslogueado.
- **`SameSite=Lax`:** un punto intermedio. La cookie se manda en navegaciones de nivel superior con métodos seguros (hacer clic en un link que te lleva al sitio, un GET), pero **no** en peticiones cross-site "silenciosas" como un POST de un formulario enviado desde otro dominio o peticiones de fondo. Como la mayoría de las acciones que importan para CSRF son POST, `Lax` frena el ataque del ejemplo manteniendo mejor usabilidad. Hoy es el valor por defecto en los navegadores modernos.

```
Set-Cookie: session=abc123; HttpOnly; Secure; SameSite=Lax
```

## Nota

SameSite es una muy buena capa, pero lo recomendable es combinarla con **tokens anti-CSRF** (un valor único por sesión/formulario que el sitio legítimo incluye y verifica; el atacante no lo conoce ni lo puede leer por la política de mismo origen). Las dos capas juntas cubren los casos donde SameSite sola no alcanza.
