# Race Conditions / TOCTOU

## Qué es una race condition

Una condición de carrera (race condition) pasa cuando el resultado de una operación depende del **orden y el momento** en que se ejecutan varios procesos en paralelo, y ese orden no está bien controlado. El caso clásico en seguridad web es el **TOCTOU** (Time-Of-Check to Time-Of-Use): hay una diferencia de tiempo entre el momento en que el sistema **chequea** una condición y el momento en que **la usa**, y en esa ventana un atacante mete más peticiones.

## El ejemplo del código de descuento de un solo uso

Pensemos un código de descuento que se puede canjear una sola vez. La lógica del servidor, simplificada, es:

1. Buscar el código en la base de datos.
2. Verificar que no esté usado (`usado = false`).
3. Aplicar el descuento / sumar el saldo.
4. Marcar el código como usado (`usado = true`).

El ataque consiste en mandar **muchas peticiones al mismo tiempo**, de modo que todas lleguen al paso 2 **antes** de que cualquiera llegue al paso 4.

Si mando 50 peticiones casi simultáneas, las 50 consultan la base en un momento donde el código todavía figura como no usado. Las 50 pasan la validación, aplican el descuento, y recién después cada una marca el código como usado. 

## Cómo se arma el ataque con herramientas

Para que las peticiones lleguen lo más juntas posible se usan técnicas de envío paralelo. El **Turbo Intruder** de Burp Suite permite scriptear el envío de decenas o cientos de peticiones y, con HTTP/1.1, usar la técnica del "last-byte sync": mandar casi toda cada petición y dejar el último byte, para después soltar el último byte de todas juntas y que el servidor las procese prácticamente en el mismo instante. Con HTTP/2 se puede mandar todo en un solo paquete (single-packet attack), que reduce todavía más la variabilidad de la red. La idea en los dos casos es la misma: achicar al máximo la ventana de tiempo entre peticiones para caer justo en la ventana TOCTOU del servidor.

## Por qué es grave y cómo se mitiga

Es crítico en sistemas financieros y de inventario: canjear saldo varias veces, retirar más plata de la que hay, comprar más stock del disponible, votar varias veces, etc.

La mitigación pasa por hacer la operación **atómica**, es decir, que el chequear-y-usar sea un solo paso indivisible:

- **Bloqueos a nivel de base de datos** (`SELECT ... FOR UPDATE`) para que mientras una transacción trabaja con esa fila, las demás esperen.
- **Transacciones con el nivel de aislamiento adecuado.**
- **Restricciones únicas (UNIQUE)** en la base, por ejemplo una tabla de "canjes" con constraint que impida registrar dos veces el mismo código para el mismo uso.
- **Locks / idempotencia** a nivel aplicación.
- Operaciones condicionales atómicas, tipo `UPDATE ... WHERE usado = false` que devuelva cuántas filas modificó, y solo si modificó 1 seguir.
