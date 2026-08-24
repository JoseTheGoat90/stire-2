# STIRE — 60-Second Pitch (English)
**Entregable 3, Clase 02 (DDSE3) — Guión, Fonética, Lenguaje Corporal y Evidencia de Prompt ROCAS**

---

## 0. Guion en Español (detallado) — Qué Hicimos y Dónde Verlo

Este guion explica, sección por sección, qué se hizo en cada entregable y dónde se puede ver.
Es la base sobre la que se armó el pitch en inglés más corto y sencillo de la sección 1.

### Entregable 1 — Bitácora de Monitoreo

**Archivo:** `MONITOREO_SEMANAL.md`, en la raíz del repositorio.

- **Encabezado:** pusimos el nombre del proyecto, el curso, el docente y el link del repositorio.
  Se ve arriba de todo el archivo.
- **§1 Equipo y Roles:** hicimos una tabla con los 4 roles que pide la guía (Líder, Frontend,
  Backend, Diseño UI/UX). Los datos de nombres y horarios quedaron marcados como `[PENDIENTE]`
  porque el historial de Git no tiene esa información — hay que llenarlos a mano.
- **§2.1 Avances del Sprint:** hicimos una lista de checks con lo que ya existe en el proyecto
  (backend, frontend, documentación) y lo que se agregó esta semana (los 3 entregables).
- **§2.2 Evidencia de Prompts:** escribimos, con la estructura ROCAS, los prompts que usamos para
  generar el documento MODESEC y el pitch, con un link directo a la evidencia completa.
- **§3 Cuellos de Botella:** anotamos los problemas reales que encontramos (por ejemplo, que no
  existe la pantalla para resolver una actividad) y las preguntas para el docente.

### Entregable 2 — MODESEC Fase II

**Archivo:** `docs/05_MODESEC_FASE_II.md`.

- **3.1 Diagrama de Contenidos:** dibujamos cómo se organiza el contenido de la clase de
  Algoritmia en 3 módulos (cortes), con sus temas y unidades de aprendizaje debajo. Se ve como
  un diagrama Mermaid y una tabla, al inicio del documento.
- **3.2 Ventana Estándar:** hicimos una maqueta en texto (dibujo con caracteres) de cómo se ve la
  pantalla típica de STIRE hoy: menú a la izquierda, contenido a la derecha. Junto a la maqueta
  hay una tabla que explica qué hace cada parte (menú, contenido, acciones) y qué partes todavía
  no existen (header y footer separados).
- **3.2.1 Fichas de Ventanas:** hicimos una ficha por cada pantalla importante: Login, Dashboard
  del Estudiante, Unidades de Aprendizaje, Resolución de Actividad, Chat con el Tutor y Progreso.
  Cada ficha dice qué texto tiene la pantalla, y marca claramente qué de audio, video o animación
  es solo una idea propuesta (porque hoy no existe en el código).
- **3.3 Guía de Metáforas:** elegimos la idea de "Laboratorio Virtual" para darle una identidad
  visual a toda la aplicación, y explicamos por qué encaja con los colores y los íconos que ya
  tiene el sistema.
- **3.3.3 Mapa de Navegación:** hicimos un diagrama que muestra cómo se mueve un estudiante, un
  docente o un administrador entre las pantallas de la aplicación, usando las 16 rutas reales que
  ya existen en el código del frontend.

### Entregable 3 — Pitch en Inglés

**Archivo:** `docs/PITCH_EN.md` (este mismo documento).

- **Guion (sección 1):** escribimos el texto de 60 segundos, en 4 partes fijas (Hook, Problem,
  Solution, Tech Stack), contando lo que hicimos esta semana.
- **Fonética (sección 2):** hicimos una tabla con la pronunciación aproximada de las palabras
  difíciles del guion (STIRE, MODESEC, ROCAS, Claude, etc.).
- **Lenguaje corporal (sección 3):** dejamos 3 gestos concretos, cada uno ligado a una frase
  exacta del guion.
- **Evidencia ROCAS (sección 4):** guardamos, uno por uno, todos los prompts que usamos para
  escribir y corregir este pitch, incluyendo los cambios que pediste tú mismo en esta
  conversación.

---

## 1. Guión del Pitch (130–140 palabras · 60 s ± 5 s)

Estructura obligatoria en 4 bloques: **Hook (0–10s) · Problem (10–25s) · Solution & Value Prop
(25–45s) · Tech Stack & CTA (45–60s)**. Marca de bloque incluida como comentario en el bloque de
código para facilitar el ensayo con cronómetro.

> **Enfoque de esta versión:** mismo contenido de la sección 0, pero con **palabras más simples**
> en inglés — frases cortas, vocabulario básico, sin tecnicismos innecesarios — para que sea
> fácil de memorizar y de pronunciar. Sigue sin enmarcar el trabajo como una carencia y sin cerrar
> con una pregunta abierta. Ver Iteración 5 en la sección 4 para el prompt que produjo este ajuste.

```
[HOOK — 0:00–0:10]
This week our team finished three things for the Class 02 sprint: a
weekly log, a design document, and this talk.

[PROBLEM — 0:10–0:25]
Class 02 asked every team for three simple things this week: a weekly
log, a design document for the app screens, and a short talk in English
about our work — nothing more, nothing less.

[SOLUTION & VALUE PROP — 0:25–0:45]
We made all three. The log shows our roles, our weekly work, and the
problems we found. The design document shows STIRE's content map, its
main screen, six app screens, one guiding idea for the whole app, and a
map of how a student, a teacher, or an admin moves between screens.

[TECH STACK & CTA — 0:45–0:60]
We used a tool called Claude Code, and a method called ROCAS, to write
and fix each document, four times. Three things, one team, one week.
Done.
```

**Conteo de palabras:** 135 palabras (dentro del rango 130–140 exigido).
**Duración estimada:** 60 s a un ritmo de ~135 palabras/minuto, ritmo natural de presentación oral.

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
| **Document** | /ˈdɒkjəmənt/ — "DÓ-kiu-ment" | El acento va en la primera sílaba, no en la última como en español "docu-MEN-to". |
| **Admin** | /ˈædmɪn/ — "ÁD-min" | El acento va en la primera sílaba, no en la segunda. |
| **Screens** | /skriːnz/ — "eskrins" | La combinación "scr" se pronuncia junta, sin vocal intermedia. |

---

## 3. Pautas de Lenguaje Corporal (3 obligatorias)

1. **Gesto de tres dedos en "three things"** (Hook) y repetirlo idéntico en "Three things, one
   team, one week" (cierre): el mismo gesto numérico abre y cierra el pitch, dándole un arco
   visual coherente de 60 segundos sin necesidad de palabras extra.
2. **Asentir con la cabeza en "no more, no less"** (final del Problem): un gesto corto y firme
   comunica que la lista de tres entregables está cerrada — no invita a pensar que falta algo
   más por mencionar.
3. **Bajar el ritmo y sostener la mirada en la palabra final "done"** (cierre del pitch): en
   lugar de una pregunta abierta, la última palabra se dice más despacio y con contacto visual
   directo, funcionando como un punto final claro, no como un gancho para más preguntas.

---

## 4. Evidencia del Prompt ROCAS y sus Iteraciones

Conforme a la rúbrica (20 % de la nota depende de esta evidencia), se documentan **cinco
iteraciones** del prompt usado con Claude Code para generar y refinar este pitch — no solo la
versión final. Las Iteraciones 3, 4 y 5 no fueron planeadas de antemano: surgieron de
correcciones reales del equipo después de revisar cada borrador, lo cual se documenta tal cual
ocurrió, como exige la rúbrica.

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

**Resultado obtenido (resumen):** el guión de 133 palabras que quitó el marco de carencia y el
cierre abierto. Este fue el resultado que se presentó al equipo para una tercera revisión.

### Iteración 5 — Guion base en español + vocabulario más simple en inglés

| Letra | Contenido del prompt |
|---|---|
| **R — Rol** | Mismo Redactor de Pitches Técnicos y Reportero de Avance de Sprint, sumando el rol de Traductor Simplificador (Plain-Language Translator), encargado de bajar el nivel de vocabulario sin perder el contenido técnico. |
| **O — Objetivo** | Dos entregables en un solo prompt: (1) escribir primero un guion detallado **en español** que explique, entregable por entregable y sección por sección, qué se hizo y en qué archivo/sección exacta se puede visualizar; (2) usar ese guion en español como base para reescribir el guion en inglés de la Iteración 4 con palabras más simples, sin perder el rango de 130–140 palabras ni la estructura de 4 bloques. |
| **C — Contexto** | El equipo pidió explícitamente: *"usa palabras mas simples que diga que hicimos en cada sección de los entregables y primero gener un guion en español bien detallado de que fue lo que se hizo en los entregables y donde se puede visualizar cada cosa"*. Esto añade dos requisitos nuevos a los de la Iteración 4: (a) trazabilidad explícita hacia dónde ver cada parte de cada entregable, y (b) vocabulario en inglés de nivel básico (evitar palabras largas o poco frecuentes como "hierarchy", "iterations", "precision"). |
| **A — Acción** | 1) Recorrer los tres entregables (`MONITOREO_SEMANAL.md`, `docs/05_MODESEC_FASE_II.md`, `docs/PITCH_EN.md`) sección por sección y escribir, en español y en primera persona del plural ("hicimos"), qué se hizo y en qué archivo/sección se visualiza — sin usar términos ROCAS ni jerga académica. 2) Insertar ese guion como nueva sección 0, antes del guion en inglés. 3) Reescribir el guion en inglés de la Iteración 4 reemplazando palabras complejas por sinónimos simples (p. ej. "content hierarchy into three modules" → "content map"; "guiding metaphor" → "guiding idea"; "iterations for precision" → "four times") sin cambiar el significado ni el conteo objetivo de palabras. 4) Actualizar la tabla fonética quitando términos que ya no aparecen en el guion (MODESEC, Hierarchy, Iterations, Deliverables) y agregando los nuevos (Document, Admin, Screens). 5) Re-anclar la pauta de lenguaje corporal 1 a la nueva frase "three things" / "Three things, one team, one week". |
| **S — Salida** | Una nueva sección 0 en español al inicio del documento (qué se hizo + dónde verlo, por entregable y por sección), el guion de la sección 1 reescrito con vocabulario más simple, la tabla de la sección 2 y la pauta 1 de la sección 3 actualizadas, y esta Iteración 5 agregada a la sección 4. |

**Resultado obtenido (resumen):** la sección 0 de este documento (guion detallado en español,
con referencia exacta a archivo y sección por cada parte de cada entregable) y el guion en
inglés de la sección 1, ahora de 135 palabras con vocabulario más simple (evita "hierarchy",
"iterations", "precision", "deliverables"), manteniendo el rango 130–140, los 4 bloques, y el
cierre declarativo sin preguntas de la Iteración 4.

---

## 5. Marco Pedagógico de Referencia

Este pitch se enmarca en el modelo **MOCAVI** (Modelo de Co-aprendizaje Virtual) de la
Universidad de Córdoba: STIRE es en sí mismo un artefacto de aprendizaje colaborativo por
proyecto, orientado a resultados de aprendizaje medibles (mastery) y a competencias del siglo
XXI (pensamiento algorítmico, autorregulación del estudio mediante repaso espaciado).

---

*Este documento corresponde al Entregable 3 de la Clase 02 (DDSE3). Se sustenta oralmente en
clase presencial junto con la evidencia de iteraciones de prompt documentada en la sección 4.*
