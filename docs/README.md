# STIRE — Índice de Documentación Técnica
**Base de Conocimiento Oficial del Proyecto · Lectura recomendada en orden**

> Este directorio `docs/` contiene toda la documentación técnica y funcional de STIRE.
> Cualquier IA o desarrollador que lea estos archivos en orden tendrá el contexto completo
> para entender, mantener y extender el sistema sin necesidad de preguntas adicionales.

---

## 📚 Mapa de Documentos

| # | Archivo | Responde a | Audiencia |
|---|---------|-----------|-----------|
| 0 | [STIRE_FUNCTIONAL_VISION.md](./STIRE_FUNCTIONAL_VISION.md) | **¿Por qué existe STIRE?** Problema pedagógico, propuesta de valor, actores, ciclo cognitivo del estudiante y roadmap. | Todos |
| 1 | [01_ARQUITECTURA_Y_DISENO.md](./01_ARQUITECTURA_Y_DISENO.md) | **¿Qué es STIRE técnicamente?** Arquitectura DDD, decisiones ADR, esquema relacional completo, módulos activos. | Backend devs, Arquitectos |
| 2 | [02_FLUJOS_Y_OPERACIONES.md](./02_FLUJOS_Y_OPERACIONES.md) | **¿Cómo funciona STIRE?** Happy path del estudiante, del docente, smoke test E2E y trazabilidad de logs. | Todos los devs |
| 3 | [03_MOTOR_Y_TUTOR.md](./03_MOTOR_Y_TUTOR.md) | **¿Cuál es el cerebro de STIRE?** Motor de evaluación (Strategy), Judge Engine (Docker Sandbox), Mastery, SM-2 y Tutor IA. | Backend devs, Investigadores |
| 4 | [04_ESTANDARES_Y_SEGURIDAD.md](./04_ESTANDARES_Y_SEGURIDAD.md) | **¿Cuáles son las reglas del juego?** Convenciones de código, seguridad XSS/RCE, escalabilidad y deuda técnica. | Todos los devs |
| 5 | [05_MODESEC_FASE_II.md](./05_MODESEC_FASE_II.md) | **¿Cómo se ve y se navega STIRE?** Diagrama de contenidos, ventana estándar, fichas de descripción (MODESEC), guía de metáforas y mapa de navegación. | Diseño UI/UX, Instruccional |
| — | [PITCH_EN.md](./PITCH_EN.md) | Pitch de 60 segundos en inglés (Entregable Clase 02), con guión, fonética y evidencia de prompt ROCAS. | Todos |

---

## 🗂️ Otros archivos en esta carpeta

| Archivo | Descripción |
|---------|-------------|
| [RELEASE_NOTES.md](./RELEASE_NOTES.md) | Historial de versiones y cambios principales por sprint. |
| `archive/` | Documentos históricos o deprecados. No forman parte de la documentación activa. |
| `testing/` | Guías y artefactos relacionados con la estrategia de pruebas. |

> La [Bitácora de Monitoreo Semanal](../MONITOREO_SEMANAL.md) vive en la **raíz** del
> repositorio (no en `docs/`), conforme a la plantilla oficial de la Clase 02.

---

## 🧭 Guía de Lectura para una IA

Si eres una IA analizando este repositorio, te recomendamos leer en este orden:

1. **`STIRE_FUNCTIONAL_VISION.md`** → Entiende el problema y la solución pedagógica.
2. **`01_ARQUITECTURA_Y_DISENO.md`** → Comprende la estructura de módulos y la base de datos.
3. **`02_FLUJOS_Y_OPERACIONES.md`** → Visualiza los flujos de usuario con diagramas Mermaid.
4. **`03_MOTOR_Y_TUTOR.md`** → Profundiza en los algoritmos: Mastery, SM-2, Judge Engine y Tutor IA.
5. **`04_ESTANDARES_Y_SEGURIDAD.md`** → Conoce las reglas de contribución, seguridad y escalabilidad.

Con estos 5 archivos tendrás el 100 % del contexto del proyecto sin necesidad de leer código fuente.

Para los entregables académicos de la Clase 02 (DDSE3), además:

6. **`05_MODESEC_FASE_II.md`** → Diseño multimedial (contenidos, ventana estándar, metáforas, navegación).
7. **`PITCH_EN.md`** → Pitch de producto de 60 segundos en inglés.
8. **[`../MONITOREO_SEMANAL.md`](../MONITOREO_SEMANAL.md)** → Bitácora de seguimiento del equipo (en la raíz del repo).

---

*Para el índice ejecutivo del proyecto, ver el [README.md raíz](../README.md).*
