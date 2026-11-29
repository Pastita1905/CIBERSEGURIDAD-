# El cifrado en el frontend como falsa sensación de seguridad

## El escenario

Un equipo de desarrollo de una app financiera cifra, con JavaScript en el navegador del usuario, todo el body de las peticiones POST y los parámetros sensibles antes de mandarlos al backend. Los arquitectos afirman que, gracias a eso, es imposible que un atacante intercepte y manipule los valores con un proxy como Burp, porque "todo viaja encriptado".

## Por qué es una falsa sensación de seguridad

El error de diseño es de base: **si el cifrado lo hace el propio navegador con JavaScript, entonces toda la lógica para cifrar (y la clave) tiene que estar presente del lado del cliente, que es justamente el lado que controla el atacante.**

El usuario (o el atacante) tiene acceso total a su propio navegador: puede leer el código JavaScript que descarga y ejecutarlo paso a paso y ver las variables. El cifrado protege el dato **mientras viaja por la red**, pero el atacante no necesita atacar la red: él está sentado en uno de los dos extremos, antes de que el cifrado ocurra y después de que el descifrado ocurra.

Es decit la petición viaja cifrada, pero el atacante tiene la máquina que cifra. Así que puede ver el dato justo antes de que se cifre, y puede cifrar cualquiera usando la misma función que usa la aplicación. El cifrado no agrega ninguna barrera real; solo agrega un paso.

Además, esto no reemplaza a HTTPS (que ya cifra el canal). Montar un cifrado propio arriba suele ser peor, porque se implementa mal y da una confianza que no corresponde.

## Pasos que haría un atacante para evadirlo

A grandes rasgos, el camino para saltear este tipo de protección es:

1. **Leer el JavaScript de la aplicación.** Como el navegador tiene que descargar el código para poder cifrar, el atacante lo lee en las herramientas de desarrollador y encuentra la función que hace el cifrado y de dónde sale la clave.
2. **Trabajar antes del cifrado, no después.** En vez de interceptar la petición ya cifrada con el proxy, el atacante se mete en el punto donde el dato todavía está en claro: por ejemplo, poniendo un breakpoint en la función de cifrado para ver y cambiar el valor antes de que se procese, o llamando a la propia función de cifrado de la página desde la consola con el valor manipulado que quiere mandar.
3. **Reusar la función legítima de la aplicación** para cifrar el payload alterado, de modo que el resultado sea un dato cifrado perfectamente válido que el backend va a descifrar y aceptar.
4. **Mandar la petición** con ese valor cifrado "a medida".

El resultado es que el backend recibe algo cifrado correctamente, lo descifra y lo procesa, sin darse cuenta de que el contenido fue manipulado. El error es que **la seguridad no puede depender de código que corre en un entorno que controla el atacante**: las validaciones y los controles tienen que estar en el servidor.
