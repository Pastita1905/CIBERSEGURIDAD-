# Banderas de seguridad en cookies de sesión

> | Sitio | HttpOnly | Secure | SameSite |
>|---|---|---|---|
> | softwareseguro | true | true | none |
> | mail.google | true | true | lax |
> | youtube | true | true | none |

Lax, significa que la cookie no se manda en peticiones cross-site

## ¿Qué protege la bandera HttpOnly?

Cuando una cookie tiene `HttpOnly`, el navegador **no deja que JavaScript la lea**. Si desde la consola o desde un script ejecuto `document.cookie`, esa cookie directamente no aparece. El navegador la sigue mandando normalmente en cada petición HTTP al servidor, pero el código que corre en la página no tiene acceso a ella.

Lo que protege concretamente es el **robo de la sesión mediante XSS**. Si un atacante logra inyectar un script en la página y con eso se lleva la cookie de sesión, la pega en su navegador y entra a la cuenta de la víctima sin necesitar la contraseña. Con `HttpOnly` activado ese script recibe un string sin la cookie de sesión y el robo no funciona.

Igual **no frena el XSS en sí**: el atacante todavía puede ejecutar código en el navegador de la víctima y hacer peticiones en su nombre mientras la página está abierta. Lo que evita es que se lleve la sesión para usarla por su cuenta.

## ¿Qué riesgo corre el usuario si la cookie no tiene Secure?

La bandera `Secure` le indica al navegador que **solo mande esa cookie por conexiones HTTPS**. Si no está, la cookie también viaja en peticiones HTTP sin cifrar.

El riesgo es que alguien que esté en la misma red que el usuario (un WiFi público de un bar o un aeropuerto, por ejemplo) pueda capturar el tráfico con un ataque Man-in-the-Middle y ver la cookie de sesión en texto plano. Aunque el sitio use HTTPS, alcanza con que en algún momento se haga una petición por HTTP (un link viejo con `http://`, una imagen cargada sin HTTPS, o el atacante forzando una redirección a la versión HTTP) para que la cookie se filtre. Con esa cookie el atacante secuestra la sesión (session hijacking) igual que en el caso anterior.

Para que una cookie de sesión esté bien configurada, lo ideal sería algo así:

```
Set-Cookie: session=abc123; Secure; HttpOnly; SameSite=Lax; Path=/
```

complementado con la cabecera HSTS (`Strict-Transport-Security`) para que el navegador directamente no intente conectarse por HTTP.
