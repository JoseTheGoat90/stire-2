# STIRE — 60-Second Pitch (English)
**Entregable 3, Clase 02 (DDSE3) — Guión, Fonética, Lenguaje Corporal y Evidencia de Prompt ROCAS**

---

## 1. Guión del Pitch (130–140 palabras · 60 s ± 5 s)

Estructura obligatoria en 4 bloques: **Hook (0–10s) · Problem (10–25s) · Solution & Value Prop
(25–45s) · Tech Stack & CTA (45–60s)**. Marca de bloque incluida como comentario en el bloque de
código para facilitar el ensayo con cronómetro.

```
[HOOK — 0:00–0:10]
Forty students in one classroom, one teacher — and by next week, most of
them have forgotten sixty percent of what you taught.

[PROBLEM — 0:10–0:25]
That's the feedback gap and the forgetting curve every algorithms
classroom faces. Same content, same pace, same test for every student —
while the teacher can't spot who's struggling until the exam already
failed them.

[SOLUTION & VALUE PROP — 0:25–0:45]
STIRE fixes this. It tracks real-time mastery on every submission,
schedules spaced repetition with the SM-2 algorithm so reviews land right
before forgetting hits, and gives every student a Socratic AI tutor —
one that guides with questions and never just hands over the code.

[TECH STACK & CTA — 0:45–0:60]
Built on NestJS, TypeORM, and MySQL, with a Docker-sandboxed judge engine
for safe code execution and a Next.js frontend. STIRE turns forgetting
into mastery — one adaptive review at a time. Let's talk.
```

**Conteo de palabras:** 132 palabras (dentro del rango 130–140 exigido).
**Duración estimada:** 60 s a un ritmo de ~132 palabras/minuto, ritmo natural de presentación oral.

---

## 2. Guía de Pronunciación Fonética

Términos técnicos y de marca que requieren atención especial en la pronunciación (notación
aproximada, no IPA estricto, pensada para hispanohablantes presentando en inglés):

| Término | Pronunciación aproximada | Nota |
|---|---|---|
| **STIRE** | /staɪr/ — "stáir" (rima con *fire*, *wire*) | Es el nombre propio del producto; decirlo siempre igual, nunca deletreado. |
| **NestJS** | /nɛst ˌdʒeɪ ˈɛs/ — "nest-yéi-ES" | Se pronuncia como tres partes: "nest" + "jay" + "ess". |
| **TypeORM** | /taɪp ɔːrm/ — "táip-orm" | "ORM" se pronuncia como una sola sílaba, rima con *form* sin la F. |
| **MySQL** | /maɪ ˈsiːkwəl/ — "mai-SÍ-kuel" | Se lee coloquialmente "My Sequel", no "My-Es-Cu-El". |
| **SM-2** | /ˌɛs ˈɛm ˈtuː/ — "ES-EM-TÚ" | Deletrear letra por letra, luego el número. |
| **Socratic** | /səˈkrætɪk/ — "so-KRÁ-tik" | El acento cae en la segunda sílaba, no en la primera. |
| **Docker** | /ˈdɒkər/ — "DÓ-ker" | La O es corta, como en *dock*, no larga como en *dote*. |
| **Next.js** | /nɛkst ˌdʒeɪ ˈɛs/ — "next-yéi-ES" | Igual patrón que "NestJS": nombre + "jay" + "ess". |

---

## 3. Pautas de Lenguaje Corporal (3 obligatorias)

1. **Pausa y ceja levantada tras "forgotten sixty percent"** (final del Hook): una pausa de
   medio segundo después del dato de impacto refuerza la sorpresa antes de pasar al bloque de
   Problema — evita que el dato se "pierda" hablando rápido.
2. **Gesto de conteo con los dedos (1-2-3) al nombrar los tres pilares** en el bloque de
   Solución ("tracks real-time mastery... schedules spaced repetition... gives every student a
   Socratic AI tutor"): ayuda visualmente a que la audiencia retenga que son exactamente tres
   componentes, no una lista abierta.
3. **Contacto visual directo + leve sonrisa en "Let's talk"** (cierre): transforma el CTA en una
   invitación personal en lugar de una frase leída, y marca claramente el final del minuto para
   quien esté cronometrando.

---

## 4. Evidencia del Prompt ROCAS y sus Iteraciones

Conforme a la rúbrica (20 % de la nota depende de esta evidencia), se documentan **dos
iteraciones** del prompt usado con Claude Code para generar y refinar este pitch — no solo la
versión final.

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

**Resultado obtenido (resumen):** el guión final de 132 palabras (dentro de 130–140), con el
bloque de Solución expandido para enumerar explícitamente los tres pilares, más la tabla
fonética de 8 términos y las 3 pautas de lenguaje corporal ancladas a momentos concretos del
guión — el contenido que se documenta en las secciones 1 a 3 de este archivo.

---

## 5. Marco Pedagógico de Referencia

Este pitch se enmarca en el modelo **MOCAVI** (Modelo de Co-aprendizaje Virtual) de la
Universidad de Córdoba: STIRE es en sí mismo un artefacto de aprendizaje colaborativo por
proyecto, orientado a resultados de aprendizaje medibles (mastery) y a competencias del siglo
XXI (pensamiento algorítmico, autorregulación del estudio mediante repaso espaciado).

---

*Este documento corresponde al Entregable 3 de la Clase 02 (DDSE3). Se sustenta oralmente en
clase presencial junto con la evidencia de iteraciones de prompt documentada en la sección 4.*
