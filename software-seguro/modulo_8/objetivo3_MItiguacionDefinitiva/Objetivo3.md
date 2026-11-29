# Consultas parametrizadas (Prepared Statements)

## Por qué las listas negras y escapar comillas no alcanzan

Muchos desarrolladores intentan parchear las inyecciones SQL con dos enfoques que son ineficientes y evadibles:

- **Listas negras:** bloquear palabras como `SELECT`, `UNION`, `OR`, etc. El problema es que es imposible listar todo. Se evade con mayúsculas/minúsculas (`SeLeCt`), comentarios en el medio (`UN/**/ION`), codificaciones, o funciones equivalentes. Siempre aparece una forma nueva de escribir lo mismo.
- **Escapar comillas:** poner una barra antes de las comillas simples. Falla en inyecciones numéricas (donde no se usan comillas), y hay técnicas para "romper" el escape según cómo maneje los caracteres la base o el encoding.

Los dos enfoques comparten el mismo error de raíz: tratan de **limpiar el dato peligroso** pero siguen metiendo la entrada del usuario dentro del texto de la consulta. Mientras el dato y el código viajen mezclados en el mismo string, siempre va a haber una forma de confundir al parser.

## Cómo funciona una consulta parametrizada

La idea central es **separar el código SQL de los datos**, para que nunca se mezclen. Con un prepared statement, la consulta se arma en dos etapas:

**Etapa 1 — Preparar.** Se le manda a la base de datos la consulta con **marcadores de posición** (`?` o `:nombre`) en lugar de los valores:

```sql
SELECT * FROM usuarios WHERE email = ? AND password = ?
```

La base recibe esto **sin los datos todavía**, lo analiza (parsea), arma el plan de ejecución y deja fijada la estructura de la consulta. En este punto ya está decidido cuál es el código, cuáles son los comandos y dónde van los datos. Eso ya no se puede cambiar.

**Etapa 2 — Ejecutar con los valores (binding).** Recién ahora se le pasan los valores a los marcadores:

```
email = "admin' OR '1'='1"
password = "loquesea"
```

La base toma esos valores y los trata **siempre como datos literales**, nunca como SQL. Entonces busca, literalmente, un usuario cuyo email sea el string `admin' OR '1'='1` (con las comillas y todo adentro), que obviamente no existe. La parte `OR '1'='1'` no se ejecuta como condición, porque llegó cuando la estructura de la consulta ya estaba cerrada.

Los prepared statements protegen los **valores** de una consulta. No se pueden parametrizar nombres de tablas o columnas ni la cláusula `ORDER BY`; si eso depende de la entrada del usuario, hay que validarlo contra una lista blanca aparte. Para el 99% de los casos (los valores en `WHERE`, `INSERT`, etc.), los prepared statements son la solución definitiva. En la práctica se usan a través del ORM o de la capa de acceso a datos del framework, que ya los implementa por debajo.

## Por qué neutraliza la inyección

Acá está lo importante: la consulta ya fue interpretada **antes** de que los datos del usuario entren. Como el motor ya decidió qué es código y qué es dato en la etapa de preparación, cuando llegan los valores no hay ninguna re-interpretación posible: lo que mande el usuario es, sí o sí, un valor, nunca un comando. **No importa qué caracteres mande** (comillas, `UNION`, `;`, `--`, lo que sea), porque no se los va a leer como SQL, se los va a guardar tal cual como el contenido del parámetro.

Por eso no hay que andar filtrando ni escapando nada: el problema deja de existir, en lugar de perseguirlo caso por caso. Es la diferencia entre poner un filtro que intenta adivinar lo malicioso, y directamente cerrar la puerta por la que entraba el ataque.
