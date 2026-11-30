# Objetivo 1: Man-in-the-Middle Local con Burp Suite

En esta actividad tenía que ponerme "en el medio" entre mi navegador y un laboratorio de Software Seguro, como lo haría un atacante, para ver todo lo que viaja y poder frenar una petición antes de que llegue al servidor.

## 1. Con qué trabajé

| Qué | Detalle |
|---|---|
| Herramienta | Burp Suite Community Edition (la versión gratuita) |
| Navegador | Firefox |
| Proxy | `127.0.0.1:8080` (la configuración por defecto de Burp) |
| Laboratorio | **Aldeas Inseguras** |
| Host del lab | `chl-70bd58ad-5f7a-47f0-bca8-96d76a58a975-aldeas-inseguras.softwareseguro.com.ar` |
| Fecha | 29/11/2026 |

## 2. Configuración

### 2.1 Levantar el proxy en Burp

Abrí Burp con un proyecto temporal y las opciones por defecto. En `Proxy → Proxy settings` se ve el *listener* en `127.0.0.1:8080`: ahí queda Burp "escuchando" para recibir el tráfico del navegador.

> **Problema que tuve:** en un momento Burp no interceptaba nada y después directamente me tiró el error *"Failed to start proxy service on 127.0.0.1:8080"*. Resultó que tenía **dos Burp abiertos a la vez**: el primero había quedado abierto desde la mañana ocupando el puerto 8080, y el segundo no podía usarlo. Yo estaba mirando el Intercept del Burp que no recibía tráfico. Cerré el viejo, reinicié el listener y anduvo. Aprendí que dos programas no pueden escuchar en el mismo puerto.

### 2.2 Configurar Firefox para que pase por Burp

Burp trae su propio navegador ya configurado, y al principio lo usé porque era más fácil. Después me di cuenta de que ese navegador viene con el proxy puesto y además **ignora los errores de certificado**, así que me salteaba justamente lo que pedía la consigna. Por eso lo hice a mano con Firefox:

`Ajustes → Configuración de red → Configuración manual del proxy`:
- HTTP Proxy: `127.0.0.1`, puerto `8080`
- Tildé *"Usar también este proxy para HTTPS"* (si no, el tráfico HTTPS no pasa por Burp)

### 2.3 Instalar el certificado CA de Burp

1. Con el proxy activo entré a `http://burpsuite` y descargué el **CA Certificate** (`cacert.der`).
2. En Firefox: `Ajustes → Privacidad y seguridad → Certificados → Ver certificados → Autoridades → Importar`.
3. Tildé *"Confiar en esta CA para identificar sitios web"*.

Así quedó: **PortSwigger CA** aparece en la lista de autoridades, al lado de las CA reales como OISTE o QuoVadis.

![Certificado PortSwigger CA instalado en Firefox](captura_certificado.png)

**¿Por qué hace falta esto?** Me costó entenderlo, así que lo explico como lo entendí. Con HTTPS, el navegador solo confía en un sitio si su certificado está firmado por una autoridad (CA) que él conoce. Cuando Burp se mete en el medio, en realidad hay **dos conexiones**: una entre mi navegador y Burp, y otra entre Burp y el servidor real. Para la primera, Burp tiene que "hacerse pasar" por el sitio, y para eso fabrica un certificado al momento y lo firma con su propia CA. Si el navegador no conoce esa CA, se da cuenta del engaño y muestra el típico error de *"conexión no segura"*. Al instalarla, le digo a Firefox *"confiá en Burp"*, y así Burp puede ver todo el tráfico descifrado.

### 2.4 Comprobar que funciona

Apenas configure el proxy e inicie el burp el historial se me lleno de telmemetria del navegador

![HTTP history con tráfico HTTPS de Firefox](captura_proxy_history.png)

## 3. Filtrar solo el laboratorio (scope)

Con tanta telemetría era imposible encontrar las peticiones del lab, así que:
1. En `Target → Site map` agregué el host del lab al **scope** (*Add to scope*).
2. Burp me preguntó si quería dejar de registrar lo que está fuera del scope y le dije que sí (por eso aparece el aviso *"Logging of out-of-scope Proxy traffic is disabled"*).
3. En el `HTTP history` activé el filtro **Show only in-scope items**.

Después de eso quedaron solo las peticiones del laboratorio, mucho más limpio.

![Scope configurado y filtro del HTTP history](captura_scope.png)

## 4. Interceptar una petición en vuelo

Esta era la parte principal. Puse `Proxy → Intercept → Intercept on`, fui al lab, completé el formulario para enviar mercancía y le di enviar.

La página del navegador **se quedó cargando** y en Burp apareció la petición, frenada. El servidor todavía no la había recibido**: estaba "en pausa" en mi máquina y yo podía leerla, cambiarle lo que quisiera, mandarla (*Forward*) o tirarla (*Drop*). Le di *Forward* y recién ahí la página terminó de cargar.

![Petición POST detenida en el Intercept de Burp](captura_intercept.png)

La petición que intercepté (corté el valor de las cookies porque son de mi sesión):

```http
POST /src/ctl/enviar_mercancia.ctl.php HTTP/2
Host: chl-70bd58ad-5f7a-47f0-bca8-96d76a58a975-aldeas-inseguras.softwareseguro.com.ar
Cookie: cf_clearance=<recortado>; _ga_MR6ZT8PJ4Q=<recortado>; _ga=<recortado>; PHPSESSID=<recortado>
User-Agent: Mozilla/5.0 (X11; Linux x86_64; rv:161.0) Gecko/20100101 Firefox/161.0
Accept: text/html,application/xhtml+xml,application/xml;q=0.9,*/*;q=0.8
Accept-Language: es-AR,es;q=0.9,en-US;q=0.8,en;q=0.7
Accept-Encoding: gzip, deflate, br
Content-Type: application/x-www-form-urlencoded
Content-Length: 68
Origin: https://chl-70bd58ad-5f7a-47f0-bca8-96d76a58a975-aldeas-inseguras.softwareseguro.com.ar
Referer: https://chl-70bd58ad-5f7a-47f0-bca8-96d76a58a975-aldeas-inseguras.softwareseguro.com.ar/
Upgrade-Insecure-Requests: 1

<cuerpo con los datos del formulario, 68 bytes>
```

**Lo que pude sacar leyendo la petición** (fui buscando qué era cada cosa):

| Lo que vi | Lo que significa |
|---|---|
| `POST` + `application/x-www-form-urlencoded` | Es un formulario HTML común. Los datos van en el cuerpo con el formato `clave=valor&clave2=valor2` |
| `/src/ctl/...ctl.php` | El backend está hecho en **PHP**. Investigando, `ctl` parece ser *controller* (el archivo que procesa la acción, como en el patrón MVC) |
| `PHPSESSID` | Es la cookie de sesión de PHP: con ella el servidor sabe quién soy |
| `cf_clearance` | Es una cookie de **Cloudflare**, así que el lab está detrás de Cloudflare |
| `_ga`, `_ga_...` | Cookies de Google Analytics |
| `Origin` / `Referer` | Dicen desde qué página se mandó el formulario |

## 5. Endpoints encontrados

Después apagué el Intercept, recorrí el laboratorio normalmente y revisé el `HTTP history` filtrado por el scope.

![Endpoints del laboratorio en el HTTP history](captura_endpoints.png)

| Método | Endpoint | Respuesta | Qué hace |
|---|---|---|---|
| `GET` | `/` | `200`, HTML (~8 KB), título *"Aldeas Inseguras"* | Es la página principal del lab. Trae toda la interfaz y el formulario para enviar mercancía. |
| `POST` | `/src/ctl/enviar_mercancia.ctl.php` | `200`, HTML (~8 KB) | **Es el endpoint importante.** Recibe los datos del formulario, procesa el envío de la mercancía y devuelve la página con el resultado. Usa la cookie `PHPSESSID` para saber qué usuario hizo la acción. |
| `POST` | `/cdn-cgi/rum?` | `204` No Content | Al principio pensé que era parte del lab porque aparecía muchas veces, pero buscando vi que es de **Cloudflare** (*Real User Monitoring*): manda métricas de cuánto tarda en cargar la página. Devuelve 204 porque solo recibe datos y no tiene nada que responder. |

## 6.Observaciones

- **El endpoint para atacar es `enviar_mercancia.ctl.php`**, porque es el único que recibe datos que yo controlo. 
- **Las validaciones del navegador no sirven de nada contra esto.** Si el formulario tiene un campo que no deja poner ciertos valores, igual lo puedo cambiar en Burp *después* de que el navegador lo validó. Si el servidor no vuelve a revisar, hay un problema..
- **El sitio está detrás de Cloudflare**, por las cookies `cf_clearance` y las rutas `/cdn-cgi/`.

## 7. Conclusión

Configuré Firefox para pasar por el proxy, instalé el certificado de Burp, **frené una petición POST del laboratorio antes de que llegara al servidor** y armé la lista de endpoints con sus métodos.

Lo más importante que entendí es que **todo lo que manda el navegador lo controla el usuario**: cabeceras, cookies, parámetros, todo se puede ver y cambiar. Por eso la seguridad no puede depender del frontend y tiene que estar siempre en el servidor.
