# Survey: el día a día del socorrista

Encuesta anónima para compañeros socorristas. **Complementa a las entrevistas, no las sustituye.** La encuesta dice **cuánto** pasa algo (por ejemplo, cuántos no fichan nunca). Las entrevistas explican **por qué**.

- **Formulario:** se crea solo con [`scripts/create-survey-form.gs`](../../scripts/create-survey-form.gs). Instrucciones dentro del archivo.
- **Duración:** unos 5–6 minutos, 26 preguntas, casi todas de marcar.
- **Objetivo:** al menos **15 respuestas** antes de cerrarla.
- **Difusión:** enlace por WhatsApp a los compañeros, con un mensaje personal.

## Criterios de diseño de las preguntas

1. **Anónima de verdad**: no se recoge el correo y no hace falta iniciar sesión. Se aclara que **no es una encuesta de la empresa**. Sin eso, nadie va a admitir que no ficha.
2. **Preguntas neutras**: nada de "aquí no ficha nadie" en el enunciado. Una pregunta que sugiere la respuesta sesga los resultados.
3. **Escalas consistentes**:
   - Comodidad, de **1 a 5** con los extremos etiquetados.
   - Frecuencia: **Nunca · Rara vez · A veces · A menudo · Siempre**.

   Si todas las preguntas de un tipo usan la misma escala, se pueden comparar entre sí. Una escala tipo "mucho, algo, poco" mezcla cantidad con frecuencia.
4. **Hechos antes que hipótesis**: preguntamos qué hacen, no si "usarían una app". Las preguntas hipotéticas dan respuestas poco fiables.
5. **Saltos lógicos**: quien ficha siempre no ve la pregunta de "¿por qué no fichas?", y quien no hace los controles de agua se salta esa sección.
6. **Pocas preguntas abiertas**, y opcionales. Son las más valiosas, pero también las que más cansan.

## Preguntas y qué hipótesis alimentan

| # | Sección | Pregunta (resumida) | Tipo | Hipótesis |
|---|---|---|---|---|
| 1 | Sobre ti | Temporadas de experiencia | Opción única | Perfil |
| 2 | Sobre ti | Tipo de piscina | Varias | Perfil |
| 3 | Sobre ti | Nº de piscinas esta temporada | Opción única | Perfil, modelo de datos |
| 4 | Sobre ti | Socorristas por turno | Opción única | Perfil |
| 5 | Fichaje | ¿Usas la web para fichar? | Opción única + salto | H1, H2 |
| 6 | Fichaje | Motivos para no fichar | Varias + otro | **H1** |
| 7 | Fichaje | ¿Consecuencias por no fichar? | Opción única | Contexto |
| 8 | Fichaje | Facilidad de la web actual | Escala 1–5 | H1 |
| 9 | Fichaje | ¿Qué haría que ficharas siempre? | Abierta | H1, H2 |
| 10 | Agua | ¿Dónde lo apuntas? | Opción única + salto | D10 |
| 11 | Agua | Comodidad del papel | Escala 1–5 | D10 |
| 12 | Agua | ¿Lo apuntas más tarde, de memoria? | Frecuencia | D10 |
| 13 | Agua | Problemas del papel | Varias + otro | D10 |
| 14 | Agua | ¿Es obligatorio el papel? | Opción única | **D10** |
| 15 | Turnos | ¿Cómo os organizáis? | Varias + otro | H3 |
| 16 | Turnos | Comodidad al organizarse | Escala 1–5 | H3 |
| 17 | Turnos | Cambios de turno con poco aviso | Frecuencia | H3 |
| 18 | Turnos | ¿La empresa se entera de los cambios? | Opción única | **H3** |
| 19 | Empresa | Canales de contacto | Varias + otro | H4, H5 |
| 20 | Empresa | Tiempo de respuesta | Opción única | H4 |
| 21 | Empresa | Agilidad de la coordinación | Escala 1–5 | H4, H6 |
| 22 | Empresa | ¿Está claro quién decide el cierre por tormenta? | Opción única | **H4**, D13 |
| 23 | Empresa | ¿Te falta material o tarda? | Frecuencia | **H5** |
| 24 | Final | Las 3 tareas que más simplificarías | Varias (máx. 3) | **Prioridad del MVP** |
| 25 | Final | Lo más incómodo de tu día | Abierta | Insights nuevos |
| 26 | Final | Voluntario para una entrevista | Texto, opcional | Reclutamiento |

> La pregunta 24 es la más importante: confirma o corrige el alcance del MVP (D8). Si "Registrar los controles del agua" sale entre las primeras, habría que reconsiderar D10.

## Cómo analizar los resultados

1. En el formulario, pestaña **Respuestas → Vincular con Hojas de cálculo**.
2. Por cada hipótesis, anota en `personas.md` (tabla de síntesis) el dato clave. Por ejemplo: "H1: el 70 % ficha a veces o menos; el motivo nº 1 es *se me olvida* (12/17)".
3. Agrupa las respuestas abiertas por temas (afinidad) y quédate con 3–5 citas literales para el caso de estudio.
4. Para el portfolio: 2–3 gráficos simples (pregunta 5, pregunta 6 y pregunta 24) cuentan la historia mejor que todos juntos.
