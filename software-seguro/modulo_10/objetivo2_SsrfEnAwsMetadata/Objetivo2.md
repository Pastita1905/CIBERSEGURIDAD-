# SSRF en AWS y la IP 169.254.169.254

## Qué es un SSRF

Un SSRF (Server-Side Request Forgery) es una falla donde un atacante logra que **el servidor haga peticiones HTTP a destinos que el atacante elige**. Pasa cuando una aplicación toma una URL de la entrada del usuario y la usa para pedir un recurso (por ejemplo, una función de "importar imagen desde URL", generar una preview de un link, o un webhook). Si no se valida ese destino, el atacante puede apuntar el servidor hacia donde quiera.

Lo peligroso es que el servidor suele estar en una posición de confianza dentro de la red: puede llegar a servicios internos que desde afuera son inaccesibles. El atacante usa al servidor como **proxy** o marioneta para alcanzar esa red interna.

## Por qué 169.254.169.254 es tan crítico en la nube

La dirección `169.254.169.254` es una IP especial (de link-local) que usan los proveedores de nube como AWS, Google Cloud y Azure para el **servicio de metadatos de la instancia** (IMDS - Instance Metadata Service). Cualquier máquina virtual que corre en AWS puede pedirle a esa IP información sobre sí misma. Está pensada para que la instancia se consulte a sí misma, así que **solo es accesible desde adentro de la propia instancia**, no desde internet.

Ahí está el problema: si hay un SSRF, el servidor vulnerable **está** adentro de la instancia. Entonces el atacante fuerza al servidor a pedir:

```
http://169.254.169.254/latest/meta-data/
```

y a partir de ahí puede ir navegando los metadatos.

## Qué información busca extraer el atacante

El premio gordo son las **credenciales temporales del rol IAM** asociado a la instancia. En la versión IMDSv1, se consiguen pidiendo:

```
http://169.254.169.254/latest/meta-data/iam/security-credentials/<nombre-del-rol>
```

Eso devuelve un JSON con un `AccessKeyId`, un `SecretAccessKey` y un `Token` de sesión. Con esas credenciales el atacante puede autenticarse contra la API de AWS **con los mismos permisos que tiene la instancia**: según qué permita ese rol, podría leer buckets de S3, tocar bases de datos, crear máquinas, moverse por toda la infraestructura cloud, etc. Por eso suele ser catastrófico: de una falla en una aplicación web se puede saltar a comprometer la cuenta de nube entera.

Además de las credenciales, por los metadatos también salen datos útiles para el reconocimiento: IDs de la instancia, la IP interna, la configuración de red, y a veces el `user-data`, que puede contener scripts de arranque con secretos hardcodeados.

## Cómo se mitiga

- **Usar IMDSv2**, que exige pedir primero un token con un PUT y una cabecera especial. Eso rompe la mayoría de los SSRF, porque un SSRF simple normalmente solo logra hacer un GET, no la secuencia completa con cabeceras personalizadas.
- **Validar y filtrar las URLs** que la aplicación va a pedir: lista blanca de dominios permitidos, rechazar IPs internas y de link-local (`169.254.0.0/16`, `127.0.0.0/8`, rangos privados).
- **Segmentar la red** para que el servidor no pueda alcanzar lo que no necesita.
- Resolver el dominio y validar la IP final (cuidado con redirecciones y con DNS rebinding).
