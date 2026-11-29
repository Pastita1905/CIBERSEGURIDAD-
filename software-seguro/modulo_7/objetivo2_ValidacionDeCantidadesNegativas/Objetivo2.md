# Validación de cantidad: el carrito con total negativo

## El escenario

Un e-commerce deja agregar productos al carrito. Interceptando la petición, cambio la cantidad del producto de `1` a `-5`. El servidor lo procesa, el total del carrito se vuelve negativo y en lugar de cobrarme, me termina sumando saldo a la cuenta.

## Por qué ocurre la falla

El problema de fondo es que el servidor **confía en un dato que viene del cliente sin validarlo**. La aplicación asume que la cantidad siempre va a ser un número positivo porque en la interfaz web el campo es un selector o un input que no deja poner negativos. Pero esa validación está solo en el frontend, y el frontend lo controla el usuario: con un proxy puedo mandar el valor que quiera, salteándome por completo lo que diga el HTML o el JavaScript.

Cuando llega `-5` al backend, el cálculo del total es una multiplicación directa:

```
total = precio * cantidad
total = 300 * (-5) = -1500
```

Y si ese total negativo después se usa para ajustar el saldo de la cuenta o el monto a pagar, el signo se da vuelta y el sistema me "devuelve" plata que nunca puse. La causa raíz es **falta de validación de tipo y de rango del lado del servidor**, que es una falla de lógica de negocio: no se rompe ninguna regla técnica, se abusa de que el sistema da por sentado algo que no comprobó.

## Cómo debería validar el desarrollador

La regla general es **validar siempre en el servidor, sin importar lo que haga el frontend**. Para este campo específicamente:

1. **Validar el tipo:** que `cantidad` sea un entero. Si viene texto, decimal raro o un array, rechazar.
2. **Validar el rango:** que sea mayor o igual a 1 y menor o igual a un máximo razonable (por ejemplo, el stock disponible). Nada de ceros ni negativos.
3. **No confiar en el precio que venga del cliente:** el precio tiene que buscarse en la base de datos a partir del ID del producto, nunca tomarlo de la petición.
4. **Recalcular el total siempre en el backend** con los datos verificados, no aceptar un total enviado por el cliente.
5. **Validar la lógica completa de la transacción** antes de confirmarla: que el monto final sea positivo, que haya stock, etc.

La idea que me llevo es que el frontend sirve para la comodidad del usuario, pero la seguridad vive en el backend. Todo lo que llega del cliente es, hasta que se demuestre lo contrario, mentira.
