# Inyección SQL a ciegas: Boolean-Based vs Time-Based

Cuando no tengo informacion de errores por parte de la aplicacion pero si puedo interpretar el comportamiento es donde se aplica intentos a "ciegas"

## Boolean-Based Blind

Consiste en lograr que la aplicación responda **distinto según si una condición es verdadera o falsa**. No puedo ver el dato, pero veo estados diferentes.

Por ejemplo, una página que muestra "Producto encontrado" o "Producto no encontrado". Inyecto condiciones:

- `... AND 1=1` → la condición es verdadera → "Producto encontrado".
- `... AND 1=2` → la condición es falsa → "Producto no encontrado".

Si esas dos devuelven respuestas distintas, ya tengo un canal: puedo hacerle preguntas de sí/no a la base de datos. La diferencia en la respuesta no tiene por qué ser un texto explícito; puede ser el largo de la respuesta, un elemento que aparece o no, etc.

## Time-Based Blind

Cuando la respuesta siempre es igual me guio por el tiempo. Inyecto una condición que, si es verdadera, obligue a la base a **esperar** unos segundos antes de responder.

Por ejemplo, condiciono a la peticion que si es verdadera demore x cantidad de tiempo. Si la respuesta es inmediata es falso por lo tanto pruebo por otro lado, en el caso contrario que demore la cantidad establecida significa que la peticion es valida.

## Cómo se extrae un nombre letra por letra

La clave es que las dos técnicas me dan respuestas de **sí/no**, así que tengo que convertir "quiero saber el nombre de la base de datos" en una serie de preguntas de sí/no. La forma típica es ir **carácter por carácter**, y para cada carácter hacer una búsqueda sobre su valor numérico (ASCII).

Por ejemplo, para la primera letra del nombre de la base:

1. Pregunto: "¿el código ASCII de la primera letra es mayor que 109 (la 'm')?". Verdadero.
2. "¿es mayor que 115 (la 's')?". Falso. Ya sé que está entre la 'n' y la 's'.
3. Sigo partiendo el rango a la mitad (búsqueda binaria) hasta quedarme con un solo valor. Digamos que da 112, que es la `p`.
4. Paso a la segunda letra y repito(se automatiza con un script).

Con búsqueda binaria, cada letra se resuelve en unas 7 preguntas (porque 2^7 = 128 cubre todo el ASCII imprimible). Así, letra por letra, reconstruyo el nombre completo (`SELECT DATABASE()`), después los nombres de las tablas, las columnas y finalmente los datos.

Esto es lentísimo a mano, por eso en la práctica se automatiza (sqlmap hace exactamente esto por detrás), pero entender el mecanismo es importante para saber qué está haciendo la herramienta y para los casos donde hay que hacerlo manual.
