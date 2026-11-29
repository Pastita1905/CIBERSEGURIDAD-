# JWT y el algoritmo "none"

## Cómo funciona un JWT normal

Un JWT tiene tres partes separadas por puntos, cada una en Base64URL:

```
HEADER.PAYLOAD.FIRMA
```

- El **header** dice qué algoritmo se usó para firmar, por ejemplo `{"alg":"HS256","typ":"JWT"}`.
- El **payload** tiene los datos (claims): `{"user":"juan","role":"user"}`.
- La **firma** se calcula aplicando el algoritmo al `header.payload` con una clave secreta que solo conoce el servidor.

Algo que me costó entender al principio es que el JWT **no está cifrado**, solo está codificado. Cualquiera puede decodificarlo y leer el payload. Lo que lo hace seguro es la firma: si cambio `"role":"user"` por `"role":"admin"`, la firma deja de coincidir y el servidor lo rechaza, porque no tengo la clave para generar una firma nueva.

## El problema con "none"

La especificación de JWT (RFC 7519) contempla los "unsecured JWT", que usan `"alg":"none"`. La idea original era para casos donde la integridad ya está garantizada por otro medio, y significa literalmente "este token no tiene firma".

El fallo está en que muchas librerías (sobre todo versiones viejas) o implementaciones caseras **leen el algoritmo desde el propio header del token** para decidir cómo verificarlo. O sea, el servidor le pregunta al token "¿cómo te tengo que verificar?" y el token, que lo controla el atacante, le contesta "no me verifiques".

Entonces el ataque es así:

1. Tomo un JWT válido mío (de un usuario normal).
2. Decodifico el header y lo cambio a `{"alg":"none","typ":"JWT"}`.
3. Decodifico el payload y lo modifico como quiera: `{"user":"admin","role":"admin"}`.
4. Vuelvo a codificar las dos partes en Base64URL.
5. Borro la firma, pero dejo el punto final: `header.payload.`
6. Mando el token al servidor.

El servidor vulnerable ve `alg: none`, entiende que no hay firma que comprobar, da el token por válido y confía en lo que dice el payload. Ahí está la clave del asunto: **nunca necesité la clave secreta**, porque el servidor directamente se saltea el paso donde se usa. Por eso puedo hacerme pasar por cualquier usuario: el payload pasa a ser simplemente texto que yo escribo y el servidor se cree.

A veces hay filtros que bloquean `"none"` exacto pero no variantes como `"None"`, `"NONE"` o `"nOnE"`, así que también conviene probarlas.

## Cómo se evita

- **Nunca confiar en el `alg` que viene en el token.** El servidor tiene que tener fijado del lado suyo qué algoritmo acepta (por ejemplo, solo `HS256` o solo `RS256`) y rechazar cualquier otro.
- **Rechazar explícitamente `none`** y cualquier variante de mayúsculas/minúsculas.
- Usar librerías actualizadas y mantenidas, que ya traen esta protección por defecto.
- Validar siempre la firma antes de leer el payload, nunca al revés.
- Como clasificación, esto cae dentro de CWE-347 (verificación incorrecta de la firma criptográfica).
