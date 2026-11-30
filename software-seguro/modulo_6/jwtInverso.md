# Objetivo 2: Ingeniería Inversa a JSON Web Tokens (JWT)

En esta actividad tenía que conseguir un **JWT**, decodificarlo y mirar qué lleva adentro. Lo más loco que aprendí es que un token que parece un montón de letras al azar en realidad **no está cifrado**: cualquiera lo puede leer sin ninguna clave. Lo decodifiqué en mi propia terminal para no tener que pegarlo en ninguna web.

## 1. ¿Qué es un JWT? (lo que entendí)

Un JWT (JSON Web Token) es una cadena que las webs usan para acordarse de quién soy después de que inicio sesión, sin pedirme usuario y contraseña en cada clic. Tiene **tres partes separadas por puntos**:

```
HEADER . PAYLOAD . FIRMA
```

| Parte | Qué lleva |
|---|---|
| **Header** | Con qué algoritmo está firmado el token |
| **Payload** | Los datos: quién soy, mi rol, cuándo vence, etc. |
| **Firma** | Un sello que evita que alguien modifique el token sin que el servidor se dé cuenta |

Lo importante: el Header y el Payload están en **Base64URL**, que **no es cifrado, es solo una forma de codificar texto**. Cualquiera que tenga el token los puede leer.

## 2. De dónde saqué el token

Primero busqué un JWT en mis propias sesiones (revisé el almacenamiento del navegador y las cookies de las plataformas del curso), pero esas apps usan **cookies de sesión de PHP (`PHPSESSID`)**, que no son JWT. Como la consigna permite **usar un sitio de pruebas**, usé el **token de ejemplo público de jwt.io**, que es un JWT válido pensado justamente para practicar y no pertenece a ninguna persona real:

```
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4gRG9lIiwiaWF0IjoxNTE2MjM5MDIyfQ.SflKxwRJSMeKKF2QT4fwpMeJf36POk6yJV_adQssw5c
```

> Dato: todos los JWT empiezan con **`eyJ`**, porque `{"` codificado en Base64 da `eyJ`.

## 3. Cómo lo decodifiqué (en la terminal, seguro)

Para no pegar el token en ninguna página, lo decodifiqué en mi máquina con un script que armé (`decodificar_jwt.sh`):

```bash
./decodificar_jwt.sh "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4gRG9lIiwiaWF0IjoxNTE2MjM5MDIyfQ.SflKxwRJSMeKKF2QT4fwpMeJf36POk6yJV_adQssw5c"
```

El script separa las tres partes por los puntos y decodifica el Base64URL del Header y el Payload. La firma no se decodifica porque son bytes, no texto.

![Resultado de decodificar el JWT en la terminal](captura_jwt.png)

## 4. Análisis del token

### 4.1 Header

```json
{
    "alg": "HS256",
    "typ": "JWT"
}
```

**¿Qué algoritmo de firma usa?** → **`HS256`** (HMAC con SHA-256).

- Es un algoritmo **simétrico**: el servidor firma y verifica con la **misma clave secreta**. Si esa clave se filtra o es débil, un atacante podría fabricar tokens válidos y hacerse pasar por cualquier usuario.
- `typ: JWT` solo indica que es un JSON Web Token.


### 4.2 Payload

```json
{
    "sub": "1234567890",
    "name": "John Doe",
    "iat": 1516239022
}
```

**¿Qué datos viajan en texto plano?** Esto es lo interesante: todo esto lo puede leer cualquiera que tenga el token, sin ninguna clave.

| Campo | Qué es | ¿Sensible? |
|---|---|---|
| `sub` (subject) | El identificador del usuario (su ID: `1234567890`) | Medio: expone el ID interno del usuario |
| `name` | El nombre del usuario (`John Doe`) | **Sí**: es un dato personal viajando a la vista |
| `iat` (issued at) | Cuándo se emitió el token (fecha en formato Unix: `1516239022` = 25/01/2018) | No |

En este token de prueba no hay un campo de **rol**, pero en una app real es muy común ver algo como `"role": "admin"` o `"isAdmin": true` en el payload. Eso también se leería en texto plano, revelando el nivel de acceso del usuario a cualquiera que capture el token.

### 4.3 Firma

La firma (`SflKxwRJSMeKKF2QT4fwpMeJf36POk6yJV_adQssw5c`) no se puede leer: son bytes del HMAC. Sirve para que el servidor compruebe que nadie modificó el header ni el payload. Si yo cambiara, por ejemplo, `name` o un `role` y reenviara el token, la firma dejaría de coincidir y el servidor lo rechazaría... **siempre que el servidor verifique bien la firma** (y no acepte `alg: none`).

## 5. Conclusión

Lo que me llevo de esta actividad:

- **Un JWT no es secreto.** El contenido se lee sin ninguna clave, así que **nunca hay que poner datos sensibles en el payload** (contraseñas, números de tarjeta, datos privados): viajan a la vista.
- **La seguridad del JWT está en la firma**, no en ocultar el contenido. Si la clave secreta es débil o el servidor acepta `alg: none`, el token se puede falsificar.
- Me sorprendió ver que un string que parece indescifrable se abre con un simple comando y muestra todos los datos adentro. Cambió bastante mi idea de qué es un "token de sesión".
