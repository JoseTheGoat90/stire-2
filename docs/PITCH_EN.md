# STIRE — 60-Second Pitch (English)
**Entregable 3, Clase 02 (DDSE3) — Guión, Fonética, Lenguaje Corporal y Evidencia de Prompt ROCAS**

---

## 1. Guión del Pitch (130–140 palabras · 60 s ± 5 s)

Estructura obligatoria en 4 bloques: **Hook (0–10s) · Problem (10–25s) · Solution & Value Prop
(25–45s) · Tech Stack & CTA (45–60s)**. Marca de bloque incluida como comentario en el bloque de
código para facilitar el ensayo con cronómetro.

> **Enfoque de esta versión:** por decisión explícita del equipo, este pitch **describe, de la
> forma más simple posible, lo que el equipo hizo esta semana** — sin enmarcarlo como una carencia
> ("nos faltaba X") y sin cerrar con una invitación abierta a preguntas. Es un reporte directo de
> tres entregables completados, punto. Ver Iteración 4 en la sección 4 para el prompt que produjo
> este ajuste.

```
[HOOK — 0:00–0:10]
This week our team completed three deliverables for STIRE's Class 02
sprint: a monitoring log, a multimedia design document, and this pitch.

[PROBLEM — 0:10–0:25]
Class 02 required three concrete things from every team this sprint: a
weekly monitoring log, a multimedia interface design following MODESEC,
and a short English pitch presenting the work — no more, no less.

[SOLUTION & VALUE PROP — 0:25–0:45]
We delivered all three. The monitoring log tracks our roles, our weekly
progress, and our blockers. The MODESEC document maps STIRE's content
hierarchy into three modules, defines its standard window, covers six
screens across the seven MODESEC categories, proposes a guiding metaphor,
and charts its full navigation map.

[TECH STACK & CTA — 0:45–0:60]
Every document was built with Claude Code, using the ROCAS prompting
method through three iterations for precision. Three deliverables, one
sprint, one team — STIRE's Class 02 work, done.
```

**Conteo de palabras:** 133 palabras (dentro del rango 130–140 exigido).
**Duración estimada:** 60 s a un ritmo de ~133 palabras/minuto, ritmo natural de presentación oral.

---

## 2. Guía de Pronunciación Fonética

Términos técnicos y de marca que requieren atención especial en la pronunciación (notación
aproximada, no IPA estricto, pensada para hispanohablantes presentando en inglés):

| Término | Pronunciación aproximada | Nota |
|---|---|---|
| **STIRE** | /staɪr/ — "stáir" (rima con *fire*, *wire*) | Es el nombre propio del producto; decirlo siempre igual, nunca deletreado. |
| **Class 02** | /klæs ˈoʊ ˈtuː/ — "clas-óu-tú" | Se lee "Class Oh Two" (dígito por dígito), no "Class Twelve". |
| **MODESEC** | /moʊˈdɛsɛk/ — "mo-DÉ-sek" | Se pronuncia como una sola palabra fluida, acento en la segunda sílaba, no deletreada. |
| **ROCAS** | /ˈroʊkɑːs/ — "RÓU-kas" | Se lee como una palabra (no letra por letra); el acento cae en la primera sílaba. |
| **Claude** | /klɔːd/ — "cloud" sin la U final, rima con *applaud* | Nombre propio de la herramienta de IA; nunca "cla-U-de". |
| **Sprint** | /sprɪnt/ — "esprínt" | La S inicial se pronuncia junto con la P, sin vocal intermedia como en español. |
| **Deliverables** | /dɪˈlɪvərəbəlz/ — "di-LÍ-ver-a-bulz" | Palabra larga y muy frecuente en el guión; ensayarla aparte antes de presentar. |
| **Hierarchy** | /ˈhaɪərɑːrki/ — "JÁI-er-ar-ki" | La H inicial sí se pronuncia (aspirada), a diferencia del español. |
| **Iterations** | /ɪtəˈreɪʃənz/ — "it-a-RÉI-shons" | Acento en la tercera sílaba; la "-tion" suena "shon", no "sion". |

---

## 3. Pautas de Lenguaje Corporal (3 obligatorias)

1. **Gesto de tres dedos en "three deliverables"** (Hook) y repetirlo idéntico en "Three
   deliverables, one sprint, one team" (cierre): el mismo gesto numérico abre y cierra el pitch,
   dándole un arco visual coherente de 60 segundos sin necesidad de palabras extra.
2. **Asentir con la cabeza en "no more, no less"** (final del Problem): un gesto corto y firme
   comunica que la lista de tres entregables está cerrada — no invita a pensar que falta algo
   más por mencionar.
3. **Bajar el ritmo y sostener la mirada en la palabra final "done"** (cierre del pitch): en
   lugar de una pregunta abierta, la última palabra se dice más despacio y con contacto visual
   directo, funcionando como un punto final claro, no como un gancho para más preguntas.

---

## 4. Evidencia del Prompt ROCAS y sus Iteraciones

Conforme a la rúbrica (20 % de la nota depende de esta evidencia), se documentan **cuatro
iteraciones** del prompt usado con Claude Code para generar y refinar este pitch — no solo la
versión final. Las Iteraciones 3 y 4 no fueron planeadas de antemano: surgieron de correcciones
reales del equipo después de revisar cada borrador, lo cual se documenta tal cual ocurrió, como
exige la rúbrica.

### Iteración 1 — Prompt inicial (generación del borrador)

| Letra | Contenido del prompt |
|---|---|
| **R — Rol** | Actúa como un Redactor de Pitches Técnicos (Technical Pitch Copywriter) especializado en presentaciones de producto de software para audiencias académicas de habla inglesa como segunda lengua. |
| **O — Objetivo** | Redactar el guión de un pitch oral de STIRE en inglés, de exactamente 60 segundos (±5 s), que un estudiante hispanohablante de pregrado pueda memorizar y presentar sin sonar artificial. |
| **C — Contexto** | STIRE es un LMS adaptativo para Algoritmia universitaria con tres pilares: mastery adaptativo (umbral 60%), repetición espaciada SM-2, y tutor IA socrático que nunca entrega el código. Backend en NestJS + TypeORM + MySQL, con Judge Engine en sandbox Docker y frontend en Next.js. La audiencia es un panel docente evaluador en un pitch de clase, no inversionistas. El presentador tiene nivel de inglés intermedio, por lo que se debe evitar vocabulario innecesariamente complejo o modismos poco comunes. |
| **A — Acción** | 1) Divide el guión en exactamente 4 bloques con marcas de tiempo: Hook (0–10s), Problem (10–25s), Solution & Value Prop (25–45s), Tech Stack & CTA (45–60s). 2) Ajusta el conteo total a 130–140 palabras. 3) Usa un dato numérico de impacto en el Hook. 4) Nombra explícitamente los tres pilares en el bloque de Solución. 5) Cierra con una llamada a la acción breve. |
| **S — Salida** | Markdown con el guión dentro de un bloque de código, marcando cada bloque temporal como comentario, y el conteo total de palabras al final. |

**Resultado obtenido (resumen):** un primer borrador de ~118 palabras, correcto en estructura de
4 bloques pero por debajo del mínimo de 130 palabras exigido por la guía, y sin tabla fonética ni
pautas de lenguaje corporal (esos elementos no se habían pedido aún en esta iteración).

### Iteración 2 — Prompt de refinamiento (ajuste de extensión y elementos faltantes)

| Letra | Contenido del prompt |
|---|---|
| **R — Rol** | Mantén el mismo rol de Redactor de Pitches Técnicos, y añade el rol secundario de Coach de Presentación Oral. |
| **O — Objetivo** | Ajustar el guión de la Iteración 1 para llegar exactamente al rango de 130–140 palabras sin romper la estructura de 4 bloques ni la naturalidad del inglés hablado, y completar los entregables faltantes de la rúbrica: guía de pronunciación fonética de los términos técnicos y 3 pautas concretas de lenguaje corporal. |
| **C — Contexto** | El borrador de la Iteración 1 quedó en ~118 palabras, corto para el rango exigido; el bloque de Solución era el más comprimido y podía ampliarse sin perder ritmo. La rúbrica pesa igual la estructura (30%), la pronunciación/fluidez (30%), el lenguaje técnico preciso (20%) y la evidencia de iteración del prompt (20%). |
| **A — Acción** | 1) Expande específicamente el bloque de Solución para nombrar los tres pilares de forma explícita y enumerable. 2) Recalcula el conteo de palabras por bloque contra el ritmo objetivo (~2.2–2.3 palabras/segundo). 3) Genera una tabla de pronunciación aproximada (no IPA estricto) solo para los términos que un hispanohablante probablemente pronuncie mal: nombre del producto, stack técnico y sigla del algoritmo. 4) Propón exactamente 3 pautas de lenguaje corporal, cada una anclada a un momento específico del guión (no genéricas). |
| **S — Salida** | Actualizar el documento Markdown existente agregando la tabla de pronunciación y la lista de pautas de lenguaje corporal, conservando el guión en bloque de código y el conteo de palabras. |

**Resultado obtenido (resumen):** el guión de 132 palabras (dentro de 130–140), con el bloque de
Solución expandido para enumerar explícitamente los tres pilares, más la tabla fonética de 8
términos y las 3 pautas de lenguaje corporal ancladas a momentos concretos del guión. Este fue
el resultado que se presentó al equipo para revisión.

### Iteración 3 — Corrección de enfoque (pitch de producto → pitch de sprint)

| Letra | Contenido del prompt |
|---|---|
| **R — Rol** | Mismo Redactor de Pitches Técnicos, sumando el rol de Reportero de Avance de Sprint (Sprint Progress Reporter). |
| **O — Objetivo** | Reescribir por completo el contenido del guión de la Iteración 2 para que ya no venda a STIRE como producto, sino que presente en 60 segundos el avance real de la semana: los entregables de la Clase 02 que efectivamente se trabajaron en esta sesión (bitácora de monitoreo, MODESEC Fase II y este pitch), manteniendo intactos la estructura de 4 bloques, el rango de 130–140 palabras y los 3 requisitos de lenguaje corporal/fonética. |
| **C — Contexto** | Al revisar el borrador de la Iteración 2, el equipo indicó explícitamente: *"el pitch debe ser de acuerdo a lo que se hizo en la semana, es decir los entregables requeridos que trabajamos"*. Ante la ambigüedad de si esto significaba (a) un pitch de producto más honesto sobre el alcance real, o (b) un pitch enteramente distinto sobre el sprint, se preguntó directamente al equipo — que confirmó la opción (b). Los nombres de los 4 bloques (Hook, Problem, Solution & Value Prop, Tech Stack & CTA) son fijos por la guía de la rúbrica y no pueden cambiarse, aunque el contenido dentro de cada uno sí. |
| **A — Acción** | 1) Hook: reemplazar el dato de impacto sobre el olvido estudiantil por la ausencia de los 3 entregables al inicio de la semana. 2) Problem: reemplazar la brecha de retroalimentación educativa por el riesgo real de que un buen backend/frontend quede invisible sin bitácora, diseño multimedial ni pitch. 3) Solution & Value Prop: nombrar explícitamente los 3 entregables trabajados y, dentro de MODESEC, los 5 componentes reales generados (mapa de contenidos, ventana estándar, fichas de 7 categorías, metáfora, mapa de navegación). 4) Tech Stack & CTA: sustituir el stack de software (NestJS/TypeORM/MySQL) por el "stack" metodológico realmente usado esta semana para producir los entregables (Claude Code + método de prompting ROCAS iterado). 5) Recalcular el conteo de palabras al rango exigido y volver a anclar las 3 pautas de lenguaje corporal y la tabla fonética a las frases nuevas. |
| **S — Salida** | Reemplazar la sección 1 (guión) y la tabla de la sección 2 (fonética) de `docs/PITCH_EN.md`, re-anclar la sección 3 (lenguaje corporal) a los nuevos momentos del guión, y agregar esta Iteración 3 a la sección 4 sin borrar el historial de las Iteraciones 1 y 2. |

**Resultado obtenido (resumen):** el guión de 140 palabras que reenfocó el pitch como avance de
sprint sobre los 3 entregables reales, en vez de venta de producto. Este fue el resultado que se
presentó al equipo para una segunda revisión.

### Iteración 4 — Simplificación (quitar marco de "carencia" y cierre abierto)

| Letra | Contenido del prompt |
|---|---|
| **R — Rol** | Mismo Redactor de Pitches Técnicos y Reportero de Avance de Sprint de la Iteración 3, ajustando el tono hacia uno más neutro y descriptivo. |
| **O — Objetivo** | Simplificar el guión de la Iteración 3 al máximo, eliminando cualquier frase que enmarque el trabajo como una carencia previa ("didn't exist yet", "stays invisible") y cualquier cierre que invite a preguntas abiertas ("Ask us anything"), reemplazándolo por un cierre firme y declarativo. |
| **C — Contexto** | El equipo revisó la Iteración 3 y pidió explícitamente: *"centra el pitch en lo que hicimos, lo mas basico posible, sin decir teniamos cosas faltantes y sin dejar abierto ni insitar a preguntas"*. La instrucción es clara y no requiere desambiguación: describir el trabajo hecho de la forma más simple posible, sin narrativa de "brecha" ni gancho de preguntas al final. |
| **A — Acción** | 1) Hook: reemplazar "didn't exist yet" por una declaración neutra de que el equipo completó tres entregables. 2) Problem: reencuadrar de "qué nos faltaba" a "qué pedía la Clase 02" — un requisito, no una carencia. 3) Solution & Value Prop: mantener el detalle real de los tres entregables (incluyendo los 5 componentes de MODESEC) pero sin lenguaje de "cerrar una brecha". 4) Tech Stack & CTA: eliminar "Ask us anything" y cerrar con una declaración firme ("...work, done.") que no busque prolongar la conversación. 5) Volver a anclar la tabla fonética y las 3 pautas de lenguaje corporal a las frases nuevas, incluyendo un gesto específico para comunicar cierre (no apertura) en la palabra final. |
| **S — Salida** | Reemplazar la sección 1 (guión), actualizar dos filas de la tabla de fonética de la sección 2, reescribir las 3 pautas de la sección 3, y agregar esta Iteración 4 a la sección 4. |

**Resultado obtenido (resumen):** el guión final de 133 palabras (dentro de 130–140) que se
documenta en las secciones 1 a 3 de este archivo — un reporte directo y sin adornos de los 3
entregables completados esta semana, sin narrativa de carencia y con un cierre declarativo en
vez de una invitación a preguntas.

---

## 5. Marco Pedagógico de Referencia

Este pitch se enmarca en el modelo **MOCAVI** (Modelo de Co-aprendizaje Virtual) de la
Universidad de Córdoba: STIRE es en sí mismo un artefacto de aprendizaje colaborativo por
proyecto, orientado a resultados de aprendizaje medibles (mastery) y a competencias del siglo
XXI (pensamiento algorítmico, autorregulación del estudio mediante repaso espaciado).

---

*Este documento corresponde al Entregable 3 de la Clase 02 (DDSE3). Se sustenta oralmente en
clase presencial junto con la evidencia de iteraciones de prompt documentada en la sección 4.*
