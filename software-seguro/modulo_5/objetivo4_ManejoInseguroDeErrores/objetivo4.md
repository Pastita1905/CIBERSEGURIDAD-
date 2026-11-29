# Mensaje de error genérico vs Stack Trace

## La diferencia

Un **mensaje de error genérico** es lo que debería ver un usuario cuando algo falla en producción: algo como "Ocurrió un error, intentá de nuevo más tarde" o una página 500 simple, a lo sumo con un código de referencia para soporte. No dice nada de cómo está hecha la aplicación por dentro. El detalle del error se guarda en los logs del servidor, donde solo lo ven los desarrolladores.

Un **stack trace** (traza de la pila) es el registro completo de la cadena de llamadas a funciones que se estaban ejecutando en el momento en que saltó la excepción. Es súper útil para debuggear, porque te dice en qué archivo, en qué línea y en qué función se rompió. El problema es cuando se muestra **en producción, directo al usuario**, porque el framework quedó en modo debug (`DEBUG=True` en Django, `display_errors=On` en PHP, la página de error de Laravel/Whoops, etc.).

## Qué información le regala al atacante

Mirando un stack trace expuesto se puede sacar:

- **Lenguaje, framework y versiones exactas** (por ejemplo, Laravel 8.x, PHP 7.4, Spring Boot 2.5). Con eso busco directamente CVEs para esas versiones.
- **Rutas absolutas del servidor** (`/var/www/html/app/Controllers/UserController.php`), que me dicen el sistema operativo, la estructura de carpetas y me sirven para ataques de path traversal o LFI.
- **Fragmentos del código fuente** alrededor de la línea que falló, con la lógica de la aplicación.
- **La consulta SQL exacta** que se rompió, cuando el error viene de la base de datos. 
- **Nombres de tablas, columnas, clases y funciones internas.**
- En algunos casos, **variables de entorno, credenciales o API keys**, porque páginas de debug como la de Django o Whoops muestran la configuración completa.
- Librerías de terceros que se están usando.

## Por qué facilita la explotación

Básicamente le saca al atacante gran parte del trabajo de reconocimiento y de prueba y error. Sin el stack trace tengo que ir a ciegas: mandar payloads y deducir por el comportamiento qué pasa del otro lado (que es lo que hacen las inyecciones "blind"). Con el stack trace la aplicación me explica sola por qué falló mi payload y qué tengo que cambiar, ahorrandome tiempo.

## Cómo se debería manejar

- Desactivar el modo debug en producción.
- Tener un manejador global de excepciones que devuelva siempre un error genérico al cliente.
- Loguear el detalle internamente (con un ID de error que se le pueda mostrar al usuario para buscarlo en los logs).
- Configurar páginas de error personalizadas para 404, 500, etc., también a nivel servidor web.
