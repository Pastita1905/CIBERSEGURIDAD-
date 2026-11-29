# Fuerza bruta vs ataque de diccionario

Los dos son ataques automatizados contra un login y en los dos la herramienta (Intruder, Hydra, ffuf, etc.) manda cientos o miles de intentos esperando que alguno devuelva un "login correcto". Lo que cambia es **de dónde salen las contraseñas que se prueban**.

## Fuerza bruta tradicional

En la fuerza bruta "pura" no hay ninguna inteligencia detrás: se generan todas las combinaciones posibles de un conjunto de caracteres para un largo dado. Por ejemplo, si sé que el PIN es de 4 dígitos, pruebo desde `0000` hasta `9999`.

La ventaja es que, si le doy tiempo suficiente, siempre encuentra la contraseña porque recorre todo el espacio. El problema es que ese espacio crece de forma exponencial. Con 4 dígitos son 10.000 intentos, pero con 8 caracteres usando minúsculas, mayúsculas y números ya son 62^8, unos 218 billones de combinaciones. Contra un formulario web, donde cada intento es una petición HTTP, eso es inviable en la práctica.

## Ataque de diccionario

Acá en vez de generar todo, uso una lista de contraseñas que ya sé que la gente usa: `123456`, `password`, `qwerty`, `admin123`, nombres, fechas, etc. Las listas más conocidas salen de filtraciones reales, como `rockyou.txt` o las de SecLists.

Se basa en que las personas eligen contraseñas predecibles. No cubre todas las combinaciones, así que si la contraseña es realmente aleatoria no la va a encontrar, pero es muchísimo más rápido y en un login real tiene muchas más chances de pegarle en pocos intentos. También se pueden aplicar reglas sobre la lista (agregar un número al final, cambiar la `a` por `@`, poner mayúscula al principio) para ampliar un poco sin llegar a la fuerza bruta completa.

**En resumen para mí:** la fuerza bruta es exhaustiva pero lenta, el diccionario es probabilístico pero rápido. En un formulario de login casi siempre se usa diccionario ya que se puede especificar el ataque segun los datos recoletados para la creacion de la lista (o credential stuffing con usuarios y contraseñas filtrados).

## Defensas que puede implementar un desarrollador

- **Rate limiting / bloqueo temporal:** limitar la cantidad de intentos por IP o por usuario en un período de tiempo, y después de X intentos fallidos bloquear la cuenta unos minutos o meter un retardo progresivo. Esto solo ya mata la viabilidad de los dos ataques.
- **CAPTCHA** después de algunos intentos fallidos, para cortar la automatización.
- **MFA (doble factor):** aunque el atacante adivine la contraseña, sin el segundo factor no entra.
- **Política de contraseñas** que rechace las que aparecen en listas filtradas (por ejemplo, verificando contra Have I Been Pwned).
- **Mensajes de error genéricos** ("usuario o contraseña incorrectos") para no confirmarle al atacante qué usuarios existen.

La que me parece más importante es el rate limiting del lado del servidor, porque sin eso las demás medidas se pueden ir esquivando más fácil.
