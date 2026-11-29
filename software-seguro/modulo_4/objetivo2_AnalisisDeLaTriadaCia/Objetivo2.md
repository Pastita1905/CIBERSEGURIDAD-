# Tríada CIA: Confidencialidad, Integridad y Disponibilidad

Prácticamente cualquier problema de seguridad termina afectando al menos uno de estos tres pilares. Los explico como los entiendo y con un ataque web que golpea a cada uno.

## Confidencialidad

Que la información solo la puedan ver las personas que tienen permiso para verla. Si alguien no autorizado logra leer datos que no le corresponden, se rompió la confidencialidad, aunque no los modifique ni los borre.

**Ejemplo:** una **SQL Injection** que le permite al atacante hacer un `UNION SELECT` y sacar la tabla de usuarios con mails y hashes de contraseñas. También un **IDOR**, donde cambio el `id=1234` por `id=1235` en la URL y veo la factura de otro cliente. En ninguno de los dos casos se modifica nada, solo se lee lo que no debería leerse.

## Integridad

Que la información sea correcta y que solo se pueda modificar por quien corresponde y de la forma prevista. Si un atacante puede alterar datos (aunque nadie se entere), se rompe la integridad.

**Ejemplo:** manipular parámetros de una petición, como cambiar el precio de un producto de `1500` a `1` en el body antes de que llegue al servidor, o un **CSRF** que hace que la víctima cambie su mail o transfiera plata sin saberlo. Los datos terminan siendo distintos a lo que deberían ser.

## Disponibilidad

Que el sistema y la información estén accesibles cuando los usuarios legítimos los necesitan. Si el servicio se cae o se vuelve tan lento que no se puede usar, se afecta la disponibilidad.

**Ejemplo:** un ataque de **denegación de servicio (DoS/DDoS)** que satura el servidor con peticiones. A nivel aplicación también existe el **ReDoS**, donde se manda un input diseñado para que una expresión regular mal escrita tarde muchísimo en procesarse y deje el servidor colgado. Otro caso es abusar de un login sin control para bloquear las cuentas de otros usuarios a propósito.
