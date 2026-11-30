# Objetivo 2: Manipulación Manual de Peticiones con Burp Repeater

En esta actividad agarré la petición que había interceptado en el objetivo anterior y me puse a jugar con ella en el **Repeater** de Burp. La idea era cambiarle cosas a mano (una cookie, el User-Agent, un parámetro) y ver qué contestaba el servidor cada vez. 

## 1. Entorno

| Componente | Detalle |
|---|---|
| Herramienta | Burp Suite Community Edition, módulo **Repeater** |
| Laboratorio | **Aldeas Inseguras** (Software Seguro) |
| Petición base | `POST /src/ctl/enviar_mercancia.ctl.php` (la que intercepté en el Objetivo 1) |
| Fecha | 29/11/2026 |

## 2. ¿Qué es el Repeater? 

El Repeater me deja tomar una petición y **reenviarla al servidor las veces que quiera, cambiándole lo que quiera**, con la respuesta al lado para comparar. La diferencia con el Intercept es que la petición no se pierde: queda ahí y la puedo editar y mandar una y otra vez. 

## 3. La petición original

Mandé la petición al Repeater con clic derecho → **Send to Repeater** (`Ctrl+R`) desde el HISTORY, y primero la envié tal cual, sin tocar nada, para tener una respuesta de referencia.

![Petición en el HTTP history antes de mandarla al Repeater](captura_historial.png)

![Petición original en el Repeater](captura_original.png)

El cuerpo de la petición (la última línea) es lo más importante, porque son los datos del formulario:

```
id_jugador_origen=32568&select_jugador_destino=10178&txt_cantidad=20
```

| Parámetro | Qué significa |
|---|---|
| `id_jugador_origen=32568` | El jugador que **manda** la mercancía (parece que soy yo) |
| `select_jugador_destino=10178` | El jugador que la **recibe** |
| `txt_cantidad=20` | Cuánta mercancía se transfiere |

**Respuesta original:** `HTTP/2 200 OK`. Además, en las cabeceras de respuesta vi un par de cosas interesantes:

- `X-Powered-By: PHP/7.4.33` → el servidor confirma que usa **PHP 7.4.33** (está bueno saber la versión exacta, porque se puede buscar si tiene vulnerabilidades conocidas).
- `Server: cloudflare` → otra vez aparece Cloudflare adelante.

![Respuesta original 200 OK](captura_resp_original.png)

## 4. Pruebas que hice

### Prueba 1: cambiar el User-Agent

Cambié el `User-Agent` original de Firefox por uno inventado: `test/1.0`

![Request con User-Agent test/1.0](captura_prueba1_useragent.png)

**Resultado:** el servidor respondió **igual, 200 OK**, sin ningún cambio.

**Lo que entendí:** al servidor no le importa el User-Agent para esta acción. Tiene sentido, porque el User-Agent lo pone el cliente y puede decir cualquier cosa, así que **nunca se puede confiar en él para seguridad**. Me sirvió para comprobar que, efectivamente, puedo mentir sobre qué navegador soy y no pasa nada.

### Prueba 2: romper la cookie de sesión (PHPSESSID)

Cambié el valor de `PHPSESSID` por uno inválido (`xd`) para ver si el servidor se daba cuenta de que mi sesión no existía. **No toqué `cf_clearance`**, porque esa es de Cloudflare y si la rompo me bloquea antes de llegar al lab.

![Request con PHPSESSID cambiado a "xd"](captura_prueba2_cookie.png)

**Resultado:** el servidor **igual respondió 200 OK** y procesó la petición.

![Respuesta con la sesión inválida](captura_resp_prueba2.png)

**Lo que me llamó la atención:** esperaba que me rechazara o me mandara al login, pero no. Con una sesión inválida igual me dejó mandar la petición de transferir mercancía. Esto me hace pensar que **el endpoint no está validando bien la sesión**, y que quizás se puede hacer la acción sin estar correctamente logueado. 

## 5. Resumen de las pruebas

| # | Qué cambié | Valor nuevo | Respuesta | ¿Qué me dice? |
|---|---|---|---|---|
| 1 | User-Agent | `test/1.0` | 200 OK | El servidor ignora el User-Agent. No se usa para seguridad. |
| 2 | Cookie `PHPSESSID` | `xd` (inválida) | 200 OK | Aceptó la petición con sesión inválida. |

## 6. Conclusión

El Repeater me resultó clave para entender una idea que venía escuchando: **todo lo que manda el navegador se puede cambiar.** Las validaciones del formulario son solo del lado del cliente, y con Burp me permite saltearlo. Lo que de verdad importa es que **el servidor vuelva a validar todo**: la sesión, los permisos y cada parámetro.

