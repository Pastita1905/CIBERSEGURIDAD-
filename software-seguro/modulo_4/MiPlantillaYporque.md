# Objetivo 3: Plantilla Base de Reporte de Vulnerabilidades

## Estructura de la plantilla

| # | Campo | Destinatario principal | Pregunta que responde |
|---|---|---|---|
| 1 | Título / Nombre del hallazgo | Todos | ¿Qué es? |
| 2 | Activo / Endpoint | Desarrollo, infraestructura | ¿Dónde está? |
| 3 | Métricas CVSS 3.1 | Seguridad, gestión de riesgo | ¿Qué tan grave es, medido de forma objetiva? |
| 4 | Criticidad | Directivos, gestión | ¿Con qué prioridad hay que atenderlo? |
| 5 | Resumen ejecutivo | Directivos, personal no técnico | ¿Qué impacto tiene para el negocio? |
| 6 | Detalles técnicos | Desarrolladores | ¿Qué componente falla y por qué? |
| 7 | Prueba de concepto (PoC) | Desarrolladores, QA | ¿Cómo lo reproduzco? |
| 8 | Recomendaciones de remediación | Desarrolladores, arquitectos | ¿Cómo lo soluciono? |
| 9 | Referencias | Todos los técnicos | ¿Dónde amplío la información? |

## 3. Explicación de cada sección

### 3.1 Título / Nombre del hallazgo
Es una frase corta que nombra la vulnerabilidad y dónde ocurre, por ejemplo *"IDOR en /api/pedidos permite ver pedidos de otros usuarios"*.

**Valor:** permite identificar el ticket de un vistazo en una lista o tablero, evita duplicados y ya sugiere el tipo de falla y su alcance.

### 3.2 Activo / Endpoint
Es la URL, el endpoint, el host o el componente exacto afectado, con el método HTTP si corresponde, por ejemplo `GET https://app.ejemplo.com/api/pedidos/{id}`.

**Valor:** delimita el alcance. El equipo sabe enseguida qué servicio, repositorio o responsable está involucrado, y se puede comprobar que el activo estaba dentro del scope autorizado.

### 3.3 Métricas CVSS 3.1
Es el puntaje (0.0 a 10.0) más el **vector** completo, calculado con la calculadora oficial de FIRST. Por ejemplo, `7.5 (CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N)`.

| Métrica | Qué mide |
|---|---|
| AV (Attack Vector) | Desde dónde se ataca: red, red adyacente, local o físico |
| AC (Attack Complexity) | Si se necesitan condiciones especiales |
| PR (Privileges Required) | Qué privilegios necesita el atacante |
| UI (User Interaction) | Si hace falta que la víctima haga algo |
| S (Scope) | Si el impacto sale del componente vulnerable |
| C / I / A | Impacto en Confidencialidad, Integridad y Disponibilidad |

**Valor:** es un estándar internacional, así que la gravedad deja de ser una opinión del pentester y se vuelve un dato medible y comparable. El vector además muestra *por qué* tiene ese puntaje, y cualquiera puede verificarlo o recalcularlo.

### 3.4 Criticidad
Es el nivel cualitativo que se desprende del puntaje CVSS:

| Puntaje CVSS | Criticidad |
|---|---|
| 0.0 | Ninguna |
| 0.1 a 3.9 | Baja |
| 4.0 a 6.9 | Media |
| 7.0 a 8.9 | Alta |
| 9.0 a 10.0 | Crítica |

**Valor:** a un directivo una palabra le dice más que un número. Le sirve para priorizar y fijar plazos de corrección, por ejemplo: crítica en 48 h, alta en 7 días, media en 30 días.

> La criticidad tiene que ser coherente con el puntaje. Un 7.3 corresponde a **Alta**, no a Media.

### 3.5 Resumen ejecutivo
Esta sección va primero en el cuerpo del reporte porque explica la vulnerabilidad en términos generales, sin tecnicismos. Le sirve tanto a una persona fuera del área de desarrollo como al desarrollador, que obtiene un panorama general antes de ver qué afecta puntualmente. Responde tres preguntas: **qué** pasa, **qué podría hacer un atacante** y **qué impacto tiene para el negocio** (datos de clientes, dinero, reputación, cumplimiento legal).

**Valor:** quien decide y asigna presupuesto entiende el riesgo en 30 segundos, sin leer código. Sin esta sección, los hallazgos graves se pierden porque "suenan técnicos".

### 3.6 Detalles técnicos
Explica con precisión qué componentes del sistema se ven afectados y la **causa raíz**: qué validación falta, qué parámetro es vulnerable, en qué capa ocurre (frontend, API, base de datos) y bajo qué condiciones. Incluye la clasificación del hallazgo (**CWE** y categoría **OWASP Top 10**).

**Valor:** el desarrollador sabe exactamente dónde mirar y por qué ocurre el problema, no solo que ocurre. Con la causa raíz se corrige el problema de fondo y no un síntoma.

### 3.7 Prueba de concepto (PoC)
Es la reproducción **paso a paso**, numerada, del hallazgo:
1. Precondiciones: cuentas, roles y herramientas necesarias.
2. Cada paso, con la petición HTTP exacta (método, cabeceras, cuerpo).
3. La respuesta obtenida y el resultado esperado frente al obtenido.
4. Capturas de pantalla (Burp Repeater, navegador, terminal).

**Valor:** es la evidencia de que la vulnerabilidad es real y no teórica. Cualquiera puede reproducirla y, después del arreglo, **volver a ejecutar los mismos pasos para verificar** que quedó corregida (retest).

### 3.8 Recomendaciones de remediación
Son las acciones **concretas** para corregir el problema, ordenadas por prioridad:
- **Corrección inmediata:** el cambio puntual en el código o la configuración.
- **Corrección de fondo:** la mejora de diseño que evita que el problema se repita.
- **Mitigación temporal**, si la corrección lleva tiempo: por ejemplo, una regla en el WAF o deshabilitar la función.

**Valor:** convierte el hallazgo en tareas accionables. El reporte no solo señala el problema, también propone el camino para resolverlo, y eso ahorra tiempo de investigación al equipo.

### 3.9 Referencias
Son enlaces a CWE, OWASP, CVE relacionados y documentación del fabricante o framework.

**Valor:** respalda el hallazgo con fuentes reconocidas y le da al desarrollador material para entender el problema en profundidad.

## 4. Valor para el usuario final que lee el ticket

- **Lectura en capas:** cada lector va hasta donde necesita. El directivo lee título, criticidad y resumen ejecutivo; el desarrollador sigue hasta la PoC y la remediación. Nadie lee de más ni se queda sin información.
- **Priorización objetiva:** CVSS y criticidad permiten ordenar decenas de hallazgos con un criterio común, sin discusiones subjetivas.
- **Reproducibilidad:** la PoC elimina el clásico *"en mi máquina no pasa"*. El hallazgo se reproduce igual en cualquier momento.
- **Accionable:** cada ticket termina con qué hacer, así que va directo al backlog del equipo.
- **Verificable:** la misma PoC sirve para confirmar el arreglo (retest) y cerrar el ticket con evidencia.
- **Profesional y consistente:** todos los hallazgos tienen el mismo formato, lo que facilita compararlos, auditarlos y generar métricas a lo largo del tiempo.
